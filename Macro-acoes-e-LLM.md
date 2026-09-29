# Macro-ações e LLM

Linha de pesquisa sobre abstração temporal: em vez de ~90 microdecisões por partida,
decidir entre poucos **planos** por rodada. Detalhes em
[`rl/RL.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/RL.md) §12d.

> Todas as medições desta página têm n = 10–12 partidas (IC de ±25 pp) e foram feitas
> contra o defensor heurístico com expectimax. Leia-as como hipóteses plausíveis, não
> como resultados estatisticamente estabelecidos.

## Macro-ações (`web/js/ai-macro.js`)

Um plano sobrescreve os **alvos** das unidades de combate pelo gancho
`YK.IA.moverComPlano`; o executor de baixo nível é a própria movimentação heurística. A
busca escolhe entre 5 planos fixos por rodada e avalia as folhas com a cabeça de valor.

## Estrategista LLM

"O LLM propõe, o simulador verifica":

- `rl/llm-planner.mjs` serializa o estado em texto, chama o modelo, descarta hexes
  ilegais (*grounding*) e converte o JSON em alvos por unidade;
- `ai-macro.js setProvedor(fn)` injeta os planos do LLM na raiz da busca;
- `rl/llm-eval.mjs` mede vitória e recompensa graduada em seeds reservadas;
- `rl/skillopt.mjs` otimiza o prompt (*skill*) num laço rollout → reflexão → gate, e só
  aceita uma edição se o score subir em seeds reservadas.

O roteamento é pelo nome do modelo (`gpt*`/`o*` → OpenAI, `claude*` → Anthropic). A
chave vem do ambiente (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY` ou `LLM_API_KEY`); o
provedor `mock` roda sem chave.

```bash
node rl/llm-eval.mjs --mock --jogos 4
OPENAI_API_KEY=$(cat ~/.openai_key) node rl/llm-eval.mjs --jogos 12 --model gpt-4o-mini
```

## Hierarquia (`web/js/ai-hier.js`)

O plano do LLM acrescenta ao prior do micro-PUCT uma atração pelas casas-alvo
(`ai-mcts.js setViesPlano`).

## Resultados (12 seeds, Israel contra a heurística)

| atacante | Israel vence |
|---|---|
| heurística | 8% |
| política gulosa | 17% |
| macro com planos fixos | 17% |
| híbrido gpt-4o-mini | 25% |
| híbrido GPT-5 | 17% |
| micro-PUCT (48 sims) | 33% |
| micro-PUCT (24 sims) | 25% |
| hierarquia gpt-4o + micro-PUCT (24 sims) | 17% |

A leitura proposta: a camada estratégica ajuda um executor **fraco** (heurística) e é
neutra ou prejudicial sobre um executor **forte** (micro-PUCT), porque distorce um prior
que já leva o valor em conta. Um gerador de planos muito mais forte (GPT-5) não mudou o
resultado, o que aponta o executor como gargalo.
