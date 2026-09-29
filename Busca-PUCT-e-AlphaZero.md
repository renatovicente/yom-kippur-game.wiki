# Busca PUCT e AlphaZero

A busca ([`web/js/ai-mcts.js`](https://github.com/renatovicente/yom-kippur-game/blob/main/web/js/ai-mcts.js))
é a opção **IA Busca** do jogo e o atacante mais forte e mais robusto do estudo.

## Como funciona

- **PUCT** no estilo AlphaZero: o prior vem da cabeça de política da rede e as folhas
  são avaliadas pela cabeça de valor.
- O **oponente e o acaso** (os dados da tabela de combate) ficam embutidos na transição:
  a heurística joga a rodada do adversário e `decisorAuto` resolve os combates. A busca
  é de agente único, sem min/max.
- Só a fase de **movimento** é ramificada; a artilharia e a resolução usam a política
  base.

Configuração padrão (`CFG`):

| parâmetro | padrão | papel |
|---|---|---|
| `simulacoes` | 48 | simulações por microdecisão |
| `cpuct` | 1,5 | exploração |
| `topK` | 6 | candidatos por nó |
| `profundidadeRodadas` | 4 | rodadas próprias à frente |
| `prior` | por lado | fonte dos candidatos (abaixo) |
| `reamostraChance` | `false` | re-amostrar combates (medido neutro e ~40% mais lento) |

## Fonte dos candidatos

| `prior` | candidatos |
|---|---|
| `politica` | top-K da cabeça de política (original) |
| `uniao` | top-K da política **∪ o lance que a heurística faria** |
| `heuristica` | candidatos e prior pelas notas da heurística (softmax nota/τ) |

Num nó de movimento há ~126 lances legais. A política concentra 74% da massa no seu
top-6, mas o lance heurístico está nesse top-6 em só **19%** das decisões. Com
`politica`, a busca só refina o "mundo" de uma política confiante e fraca.

Mesmo modelo (`ISR_selfplay`), 48 simulações, contra a heurística padrão, n = 200:

| prior | Israel vence |
|---|---|
| política (top-6) | 23,5% [18,2–29,8] |
| **união** | **55,0%** [48,1–61,7] |

Com o modelo re-treinado `ISR_v3`, a busca em união também torna o atacante muito mais
**robusto** (n = 60):

| defensor | `ISR_v3` guloso | PUCT `ISR_v3`, união |
|---|---|---|
| heurística padrão | 89,7% | 95,0% |
| GNN antigo | 3,3% | 31,7% |
| GNN re-treinado | 0,0% | 16,7% |
| heurística CEM | 0,0% | 48,3% |

**No defensor o efeito se inverte.** Um PUCT do Egito com prior heurístico deixa o
`ISR_v3` vencer 41,7%; com prior de política, 3,3%. O atacante re-treinado aprendeu a
explorar a doutrina heurística, e o prior heurístico a reimporta. Por isso a
configuração do jogo é por lado: **Israel usa `uniao`, Egito usa `politica`**.

```js
// ai-mcts.js
const CFG = { /* ... */ lado: { ISR: { prior: 'uniao' }, EGY: { prior: 'politica' } } };
const URL_VALOR = { ISR: 'models/ISR_v3.json', EGY: 'models/EGY_v2.json' };
```

## Histórico

1. **Rollouts até o fim com a heurística** — descartado: ficou abaixo da própria
   heurística e levava 70–90 s por partida.
2. **PUCT + valor** — o valor domina o prior: um modelo de política mais forte, mas com
   crítico pior, rende menos como motor de busca.
3. **"Saturação em ~33%"** com mais simulações — medida com n = 12 (IC ±25 pp) e causada
   pela poda de candidatos, não pelo valor. Corrigida pelo prior em união.

## Laço AlphaZero (`rl/az_*`)

Pipeline completo: a busca expõe π (visitas) com ruído de Dirichlet e temperatura;
`az_selfplay.mjs` gera `(obs, máscara, π, z)`; `az_train.py` treina com a perda
AlphaZero, aquecido dos checkpoints PPO; `az_eval.mjs` e `az.py` orquestram.

| variante (10 seeds, contra a heurística) | Israel | Egito |
|---|---|---|
| base (valor PPO) | 30% | 70% |
| AZ ingênuo (política + valor) | 0% | 60% |
| AZ só valor, auto-jogo | 0% | 80% |
| AZ só valor, alvos balanceados | 10% | — |

O re-treino ingênuo degrada a política; o modo só-valor melhora o defensor e piora o
atacante, cujos registros de auto-jogo são quase todos derrotas. Superar o valor PPO
exigiria dados em larga escala e alvos com bootstrap. Estes números têm n = 10 e servem
como indicação, não como resultado estabelecido.
