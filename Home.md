# A Guerra do Yom Kippur — versão digital e estudo de RL

Esta wiki documenta a versão digital jogável do wargame de tabuleiro **A Guerra do Yom
Kippur** (Wargame II) e o estudo de aprendizado por reforço (RL) feito sobre ela. O jogo
simula a travessia israelense do Canal de Suez em outubro de 1973: Israel ataca,
atravessa o canal por uma ponte de engenharia e tenta tomar objetivos na margem oeste;
o Egito defende.

O projeto tem três partes:

| parte | onde | o que é |
|---|---|---|
| **O jogo** | `web/` | tabuleiro, peças, tabelas e regras reconstruídos da documentação original; roda no navegador, sem build |
| **As IAs** | `web/js/ai*.js`, `web/models/` | heurística, redes treinadas por PPO e busca PUCT, todas jogáveis no próprio jogo |
| **O estudo de RL** | `rl/`, `paper/` | ambiente, treino, busca, AlphaZero, LLM, arena de avaliação, Nash da população e o paper |

## Comece por aqui

- **Quero jogar** → [[Como jogar|Como-jogar]]
- **Quero entender as regras** → [[Regras do jogo|Regras-do-jogo]]
- **Quero entender o código** → [[Arquitetura do código|Arquitetura-do-codigo]]
- **Quero entender as IAs** → [[IA heurística|IA-heuristica]], [[Redes neurais e PPO|Redes-neurais-e-PPO]],
  [[Busca PUCT e AlphaZero|Busca-PUCT-e-AlphaZero]], [[Macro-ações e LLM|Macro-acoes-e-LLM]]
- **Quero os resultados** → [[Revisita da avaliação|Revisita-da-avaliacao]] e [[Paper]]
- **Quero reproduzir** → [[Reproduzir os experimentos|Reproduzir-os-experimentos]]
- **Quero publicar o jogo** → [[Implantação na AWS|Implantacao-na-AWS]]

## Resultado principal em uma frase

Todo agente treinado contra um único oponente foi explorável por alguma
contra-estratégia; no **equilíbrio de Nash de uma população** de 8 atacantes e 6
defensores, **Israel vence 17% das partidas**, jogando a busca PUCT com candidatos em
união contra o GNN re-treinado do Egito. O defensor mantém a vantagem, mas o antigo
"teto estrutural de 33%" do atacante era um artefato de avaliação. Detalhes em
[[Revisita da avaliação|Revisita-da-avaliacao]].

## Documentos no repositório

A wiki resume e organiza estes documentos, que continuam sendo a referência detalhada:

- [`README.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/README.md) — visão geral e comandos
- [`REGRAS.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/REGRAS.md) — regras completas
- [`IA.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/IA.md) — a IA heurística em detalhe
- [`rl/RL.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/RL.md) — diário do estudo de RL, seção por seção
- [`paper/paper.pdf`](https://github.com/renatovicente/yom-kippur-game/blob/main/paper/paper.pdf) — paper em inglês (NeurIPS, preprint)
- [`PAPER.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/PAPER.md) — versão em português
