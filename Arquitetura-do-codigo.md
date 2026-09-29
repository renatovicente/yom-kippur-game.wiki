# Arquitetura do código

O jogo é HTML/CSS/JavaScript puro, sem build. O mesmo motor roda no navegador e no
Node.js, e o ambiente de RL usa exatamente o código que o jogador usa: não há uma
reimplementação das regras para o treino.

## Estrutura

```
web/                     o jogo
  index.html             tela inicial e tabuleiro
  js/map-data.js         tabuleiro gerado (538 hexágonos, estradas, canais) — não editar à mão
  js/units.js            as 45 peças
  js/rules.js            regras: movimento, engajamento, combate, CRT, vitória
  js/game.js             máquina de fases e escolhas automáticas de resolução (decisorAuto)
  js/ai.js               IA heurística, pesos por lado
  js/rl-core.js          codificação de estado e ação compartilhada entre treino e jogo
  js/ai-neural.js        interpretador das redes (MLP/CNN/GNN)
  js/ai-mcts.js          busca PUCT
  js/ai-macro.js         macro-ações
  js/ai-hier.js          hierarquia LLM + PUCT
  js/ui.js               tabuleiro SVG e interface
  models/                modelos exportados + manifest.json
rl/                      ambiente, treino, busca, AlphaZero, LLM, arena, CEM, Nash
  exp/                   configurações e resultados da revisita da avaliação
tests/                   testes do motor e de conformidade
paper/                   paper (LaTeX, PDF, estilo NeurIPS, figura do tabuleiro)
work/build_mapdata.py    gerador do tabuleiro (+ mapdata_raw.json)
deploy/aws/              CloudFormation + script de deploy
```

## Camadas

```
          ui.js (SVG, interação)
                 │
    game.js (fases, turno, decisões de resolução)
                 │
       rules.js + map-data.js + units.js   ◄── motor puro, sem DOM
                 │
  ┌──────────────┼───────────────┬──────────────────┐
ai.js       ai-neural.js     ai-mcts.js        ai-macro.js / ai-hier.js
heurística  redes (JSON)     PUCT + valor      planos + LLM
                 ▲
           rl-core.js  ◄── mesma codificação usada por rl/env.mjs no treino
```

- `rules.js` não conhece a interface: recebe um estado e devolve estados ou listas de
  lances legais. Isso permite jogar milhares de partidas por minuto no Node.
- `rl-core.js` define a observação (20 planos de 538 casas + fase + 8 escalares, 10.776
  floats) e o espaço de ação (539 ações: uma casa ou `PASSAR`). Treino e jogo importam
  o mesmo arquivo, o que elimina divergência de codificação.
- As redes são exportadas como uma lista de camadas em JSON; `ai-neural.js` interpreta
  essa lista, então o navegador roda MLP, CNN e GNN sem bibliotecas.

## O tabuleiro

- Extraído do mapa original por classificação de cores e revisado manualmente.
- Gerador: `work/build_mapdata.py` → `web/js/map-data.js`. **Edite sempre o gerador**
  (os overrides ficam lá), nunca o JS gerado.
- Convenção da grade: colunas 01–25 flat-top, colunas pares deslocadas para baixo;
  margem oeste = colunas ≤ 12; a ponte de Ismaília é a aresta (1202, 1303).
- O canal de água doce é um elemento de **aresta** entre hexágonos, como no mapa.

## Testes

```bash
node tests/test.mjs              # motor (78 testes)
node tests/compliance.mjs        # conformidade às regras (133 verificações)
node rl/test-parity.mjs          # paridade Python↔JS dos logits e do valor (erro < 1e-8)
```

Rode os três antes de qualquer mudança no motor, na codificação ou no exportador de
modelos.

## Fora do repositório

- `rl/runs/` — checkpoints de treino (3,8 GB); os modelos usados estão exportados em
  `web/models/`.
- `files/` — documentação original digitalizada do jogo (material de terceiros).
- `work/` — imagens e artefatos da extração do mapa (150 MB); só o gerador e os dados
  brutos são versionados.
