# Redes neurais e PPO

O detalhamento completo está em [`rl/RL.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/RL.md)
(§1–§12). Os números marcados como antigos foram medidos contra a heurística **sem
expectimax**; a [[Revisita da avaliação|Revisita-da-avaliacao]] explica por que eles não
valem contra o oponente atual.

## O ambiente

`rl/env.mjs` é um ambiente estilo *gym* sobre o motor real do jogo, executado em
processos Node (`rl/worker.mjs`) e controlado pelo treinador Python.

| elemento | definição |
|---|---|
| episódio | uma partida: 6 rodadas, ~90 microdecisões da política por lado |
| decisão | destino de uma unidade, casa de entrada de reforço ou alvo de artilharia |
| ação | inteiro 0–538: uma casa (0–537) ou `PASSAR` (538) |
| máscara | 539 posições com os lances legais, vinda do próprio motor |
| observação | 20 planos de 538 casas + fase + 8 escalares = 10.776 floats |
| recompensa | terminal: decisiva ±1,0, parcial ±0,6, marginal ±0,3 |
| oponente | heurística (com pesos configuráveis), rede fixa ou mistura de agentes |

As escolhas da fase de resolução (baixas, recuo, avanço) usam a heurística para os dois
lados.

## Arquiteturas (`rl/nets.py`)

| arquitetura | tronco | parâmetros | ideia |
|---|---|---|---|
| **MLP** | duas camadas densas sobre o vetor de 10.776 | 2,86 M | ignora a estrutura espacial |
| **CNN** | convoluções 3×3 sobre a grade 22×25 | ~18 mil | padrões de vizinhança local |
| **GNN** | message passing sobre o grafo hexagonal real | ~6,7 mil | respeita a topologia exata |

Todas têm uma cabeça de política (logits por casa + `PASSAR`, com máscara) e uma cabeça
de valor. O exportador (`rl/export_ckpt.py`) grava a rede como lista de camadas em JSON,
e `web/js/ai-neural.js` a interpreta no navegador. `rl/test-parity.mjs` confere os 539
logits e o valor contra o PyTorch (erro < 1e-8 nas três arquiteturas).

## Treino

- **PPO** com máscara (`rl/train.py`): clip 0,2, γ = 1, GAE λ = 0,95, lr 3e-4.
- **Fase A** — cada lado treinado contra a heurística.
- **Fase B** — self-play em liga (`rl/selfplay.py`): cada lado com sua arquitetura,
  parte dos ambientes contra checkpoints antigos do oponente.
- **Self-play estabilizado** (`rl/research.py`): shaping por potencial, assimetria de
  taxas de aprendizado e âncora de KL na política da Fase A.
- **Opções da revisita** em `train.py`:
  - `--init ckpt.pt` aquece a partir de um checkpoint (inclusive do esquema antigo
    `tronco/cab_*`);
  - `--pesos '{...}'` muda os pesos da heurística oponente;
  - `--oponente '{"tipo":"neural","modelo":"..."}'` ou `'{"tipo":"mistura",...}'` treina
    contra uma rede fixa ou uma mistura de agentes (usado no passo PSRO).

## O que se aprendeu

**Adequação arquitetura × lado (antigo, contra a heurística sem expectimax).**

| lado | MLP | CNN | GNN |
|---|---|---|---|
| Egito (defensor, reativo) | 100% | — | 92% |
| Israel (atacante, planejamento longo) | 97% | 0% | 0% |

Uma ablação mostrou que a falha de CNN/GNN no atacante é de **capacidade e estabilidade
de otimização**, não de viés indutivo: um GNN 7× mais largo, nas mesmas condições,
aprende a vencer.

**Self-play ingênuo degrada o atacante.** Num jogo que favorece o defensor, o atacante
colapsa para 0% contra o defensor em co-treino; shaping, assimetria e âncora de KL
mitigam, mas não resolvem.

**Re-treino contra o defensor atual (revisita).** O MLP da Fase A cai de 86,7% para
14,0% quando o defensor heurístico passa a usar expectimax. Aquecido desse checkpoint e
re-treinado por 30 updates contra o defensor atual, volta a **86,8%** [83,1–89,7]
(`web/models/ISR_v3.json`). O treino é instável (colapsa para 0% depois do update 50),
então o checkpoint é escolhido por validação na arena com n grande.

**O GNN re-treinado do Egito** (`EGY_v2.json`) é o defensor de equilíbrio: nenhum
atacante conhecido passa de 17% contra ele.
