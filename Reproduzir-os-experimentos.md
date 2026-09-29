# Reproduzir os experimentos

## Requisitos

- **Node.js ≥ 18** (usado com a 25);
- **Python 3** com **PyTorch** e **NumPy** (usado com torch 2.12 e numpy 2.4);
- para as partes com LLM: `OPENAI_API_KEY` ou `ANTHROPIC_API_KEY` no ambiente.

Os checkpoints de treino (`rl/runs/`, 3,8 GB) não estão no repositório; os modelos
usados estão exportados em `web/models/`, e os checkpoints da revisita em
`rl/exp/modelos/`.

## Testes

```bash
node tests/test.mjs              # motor (78 testes)
node tests/compliance.mjs        # conformidade às regras (133 verificações)
node rl/test-parity.mjs          # paridade Python↔JS
```

## Treino PPO

```bash
# Fase A: um lado contra a heurística
python3 rl/train.py --side ISR --arch mlp --updates 150 --procs 4 --envs 4

# atacante re-treinado contra o defensor atual, aquecido da Fase A
python3 rl/train.py --side ISR --arch mlp --init rl/runs/ISR_v2/ckpt_0150.pt --updates 40

# defensor contra uma rede fixa
python3 rl/train.py --side EGY --arch gnn --oponente '{"tipo":"neural","modelo":"web/models/ISR_v3.json"}'

# self-play em liga
python3 rl/selfplay.py --arch-isr mlp --arch-egy gnn --updates 200
```

## Exportar para o navegador

```bash
python3 rl/export_ckpt.py rl/runs/<run>/ckpt_0030.pt web/models/<nome>.json mlp
```

## Avaliação

```bash
# arena paralela com IC de Wilson
node rl/arena.mjs --isr '{"tipo":"neural","modelo":"web/models/ISR_v3.json"}' --egy heur --n 300

# pesos da heurística por CEM
node rl/cem.mjs --lado ISR --oponente heur --fixo '{"expectimax":false}'

# matriz atacante × defensor e Nash
node rl/exp/matriz.mjs rl/exp/m2a.json 8
node rl/exp/juntar.mjs saida.json rl/exp/m2a_res.json rl/exp/m2b_res.json
```

## Configurações e resultados da revisita (`rl/exp/`)

| arquivo | conteúdo |
|---|---|
| `ponte_expectimax.*` | expectimax por lado e variantes da doutrina da ponte |
| `cem_isr_vs_heur.*` | CEM de Israel contra o defensor padrão |
| `cem_egy_vs_isrv3.*` | CEM do Egito contra `ISR_v3` |
| `cem_isr_vs_egyv2.*` | CEM de Israel contra `EGY_v2` |
| `m1_puct_candidatos*` | PUCT: candidatos da política × união |
| `m2a/b/c*` | matriz de população (heurísticas e redes) |
| `m3a/b*` | células com busca |
| `pop0_nash.json` | Nash da população 6 × 5 |
| `pop_final_nash.json` | Nash da população final 8 × 6 |
| `psro1_mistura_isr.json` | mistura israelense usada no passo PSRO |

## LLM

```bash
node rl/llm-eval.mjs --mock --jogos 4                                  # sem chave
OPENAI_API_KEY=$(cat ~/.openai_key) node rl/llm-eval.mjs --jogos 12 --model gpt-4o-mini
```

Guarde a chave fora do repositório e leia-a na linha de comando, como acima.

## Mais detalhes

Cada linha de pesquisa, com comandos e hiperparâmetros, está em
[`rl/RL.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/RL.md). Uma
explicação visual está em [`rl/explicacao.html`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/explicacao.html).
