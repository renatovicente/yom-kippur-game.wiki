# IA heurística

A IA heurística ([`web/js/ai.js`](https://github.com/renatovicente/yom-kippur-game/blob/main/web/js/ai.js))
joga qualquer lado usando o mesmo motor de regras que o jogador humano, sem ver nada
além do estado público e sem bônus. Ela é gulosa: em cada fase avalia as opções
imediatas com uma função de pontuação e executa a melhor. É também o **oponente de
referência** de todo o estudo de RL. A descrição completa está em
[`IA.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/IA.md).

## Como decide

| fase | função | decisão |
|---|---|---|
| movimentação | `moverIA` | entrada de reforços e destino de cada unidade |
| designação de ataques | `prepararAtaques` + `alocarBarragens` | os combates são obrigatórios; decide só a artilharia de barragem |
| cobertura defensiva | `alocarCobertura` | artilharia de cobertura nos combates mais perigosos |
| resolução | `decisorAuto` (`game.js`) | quem sofre baixas, recuo, avanço |

O comportamento estratégico (defender Ismaília, escoltar a engenharia, caçar a ponte)
emerge das **listas de alvos** de cada unidade (`alvosDe`), não de um planejador. O
destino de cada unidade é escolhido pela função `pontuar`, que soma progresso até o
alvo, ocupação do alvo, qualidade do combate que o destino compromete, exposição,
terreno e inércia.

## Expectimax na tabela de combate

Como o combate é obrigatório, parar adjacente a um inimigo é comprometer-se a atacá-lo.
A heurística tem dois modos para pontuar esse compromisso:

- **pesos fixos por coluna** (+70 na coluna +2, −25 na coluna "=", −100 nas negativas);
- **expectimax** (padrão): o valor esperado exato do combate sobre a distribuição de
  2d6, `ev × E[U]`, calculado por `valorEsperadoCombate` em `rules.js`.

O expectimax fortalece muito o defensor e piora levemente o atacante. Medido com n = 600
(Israel vence):

| | Egito com expectimax | Egito sem |
|---|---|---|
| **Israel com expectimax** | 11,3% | 23,8% |
| **Israel sem** | 18,3% | 31,7% |

Ligar o expectimax nos dois lados mudou o oponente de referência no meio do estudo, o
que explica o falso "teto de 33%" ([[Revisita da avaliação|Revisita-da-avaliacao]]).

## Pesos por lado

Os pesos ficam em `PESOS_PADRAO` e podem ser ajustados separadamente para cada lado:

```js
YK.IA.setPesos('ISR', { expectimax: false, dist: 4.5 });
YK.IA.getPesos('EGY');
YK.IA.resetPesos();
```

| peso | padrão | papel |
|---|---|---|
| `dist` | 10 | atração pelo alvo mais próximo (por hex de distância) |
| `alvo` | 80 | ocupar um alvo |
| `expectimax`, `ev` | `true`, 65 | modo de pontuar combates e sua escala |
| `apoioEngaja` | 80 | penalidade para artilharia/engenharia engajada |
| `exposicao`, `expRazao` | 30, 2 | penalidade por terminar isolado perto de força inimiga |
| `terreno`, `inercia` | 2, 1 | preferência por terreno defensivo e por ficar parado |
| `artDist` | 6 | posicionamento da artilharia a (alcance − 1) do inimigo |
| `ponte*`, `guardaPonte` | — | doutrina da ponte israelense (local, escolta) |
| `cacaRaio` | ∞ | raio em que unidades egípcias caçam a engenharia |

> **Não altere `PESOS_PADRAO`** sem reavaliar tudo: a heurística padrão é o oponente de
> referência de todos os números publicados.

## Pesos otimizados por CEM

O método da entropia cruzada (`rl/cem.mjs`) otimizou os pesos com validação em 1000
partidas nunca vistas:

| otimização | antes | depois |
|---|---|---|
| Israel (sem expectimax) contra o defensor padrão | 18,6% | **50,8%** |
| Egito (com expectimax) contra o atacante re-treinado `ISR_v3` | Egito 12,9% | **Egito 100%** |

Os dois lados convergem para o mesmo ajuste: **menos atração por alvos distantes**
(`dist` ≈ 3–4,5 em vez de 10). No Egito, só as unidades a até 10 hexes caçam a
engenharia (`cacaRaio` = 10). Os pesos ficam em `rl/exp/cem_*.json` (campo `final`) e
não entram no jogo, para não mover o oponente de referência.

## Limitações

- horizonte de uma jogada, sem sacrifícios posicionais deliberados;
- coordenação implícita pela ordem de movimento, não planejada;
- o atacante heurístico instala a ponte em só **40%** das partidas, tarde; nenhuma
  variante de doutrina da ponte melhorou isso de forma significativa. O gargalo é
  escoltar a engenharia até o canal, não escolher o local.
