# Revisita da avaliação

Em setembro de 2026 uma auditoria com avaliação paralela e amostras grandes derrubou a
conclusão central do estudo original, a de um "teto estrutural de ~33%" para o
atacante, e cobriu as alavancas de melhoria dos dois lados. O relato completo está em
[`rl/RL.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/rl/RL.md) §12e
e na seção *Revisiting the Evaluation* do [[Paper]].

## Arena de avaliação

`rl/arena.mjs` joga partidas completas em paralelo (worker_threads, fila dinâmica) e
reporta a taxa de vitória com **intervalo de Wilson a 95%**. Cada partida pode ter sua
própria configuração de agentes e de pesos da heurística, e as execuções reproduzem bit
a bit as sequenciais.

```bash
node rl/arena.mjs --isr '{"tipo":"neural","modelo":"web/models/ISR_v3.json"}' --egy heur --n 300
node rl/arena.mjs --isr '{"tipo":"puct","valor":"web/models/ISR_v3.json","prior":"uniao"}' --egy heur --n 200
```

Tipos de agente: `heur`, `{"tipo":"neural","modelo":...}` e
`{"tipo":"puct","valor":...,"sims":...,"topK":...,"prior":...}`.

> **Regra do projeto:** avalie com n ≥ 300 e reporte o IC. Com n = 12 o IC de 95% tem
> ±25 pontos percentuais e não distingue quase nada.

## Diagnóstico

**O oponente mudou no meio do estudo.** Ligar o expectimax nos dois lados fortaleceu
muito o defensor heurístico, e todos os números posteriores foram medidos contra ele,
inclusive os de modelos treinados contra o defensor antigo:

| defensor heurístico | heurística × heurística | MLP da Fase A |
|---|---|---|
| sem expectimax (época do treino) | 29,7% [24,8–35,1] | **86,7%** [80,3–91,2] |
| com expectimax (desde junho) | 15,3% [11,7–19,8] | **14,0%** [9,3–20,5] |

**Amostras pequenas.** As comparações antigas com n = 10–12 não são distinguíveis entre
si.

**Modo de falha do atacante heurístico.** A ponte é instalada em só 40% das partidas,
tarde; 68% das partidas terminam sem nenhuma unidade israelense a oeste. A "vitória
decisiva egípcia por atrito" é, na prática, falha de travessia.

## Alavancas testadas

| alavanca | lado | resultado |
|---|---|---|
| re-treinar contra o defensor atual | Israel | 14% → **87%** contra a heurística |
| lance heurístico nos candidatos do PUCT (`uniao`) | Israel | 23,5% → **55%** |
| pesos da heurística por CEM | Israel | 18,6% → **50,8%** (validação, n = 1000) |
| pesos da heurística por CEM | Egito | contra `ISR_v3`: Egito 12,9% → **100%** |
| expectimax só no defensor | ambos | Israel +7 pp desligando o seu; −12 a −13 pp quando o Egito liga o dele |
| doutrina da ponte (local, escolta) | Israel | nenhuma variante melhora de forma significativa |
| PUCT do Egito com prior heurístico | Egito | **negativo**: reimporta a doutrina que o atacante explora |
| PSRO, melhor resposta do Egito | Egito | GNN que vence 91–97% da mistura israelense |
| PSRO, melhor resposta de Israel | Israel | **colapsou** para 0% |

## Exploração mútua

Todo agente treinado contra um único oponente foi explorável. Matriz de população
(`rl/exp/pop_final_nash.json`, Israel vence, %; n = 300 nas células de heurística e rede,
40–60 nas de busca):

| atacante \ defensor | heur. padrão | heur. CEM | GNN antigo | **GNN re-treinado** | GNN PSRO | PUCT (prior heur.) |
|---|---|---|---|---|---|---|
| heurística padrão | 13,7 | 16,0 | 13,3 | 9,3 | 8,7 | 15,0 |
| heurística sem expectimax | 14,3 | 21,0 | 13,0 | 8,3 | 14,3 | 5,0 |
| heurística CEM (vs padrão) | 47,3 | **63,3** | 14,3 | 12,7 | 0,3 | 5,0 |
| heurística CEM (vs GNN) | 42,0 | 31,3 | 14,3 | 16,0 | 3,0 | 11,7 |
| MLP Fase A | 21,0 | 0,3 | **58,0** | 4,0 | 10,0 | 21,7 |
| MLP re-treinado (`ISR_v3`) | **89,7** | 0,0 | 3,3 | 0,0 | 9,3 | 41,7 |
| MLP PSRO | 0,0 | 5,3 | 0,0 | 0,0 | 1,7 | 0,0 |
| **PUCT re-treinado (união)** | **95,0** | 48,3 | 31,7 | **16,7** | 25,0 | **77,5** |

O atacante de 90% contra a heurística perde para **qualquer** defensor neural. O
defensor CEM anula o atacante re-treinado.

## Equilíbrio de Nash da população

`rl/nash.mjs` resolve o jogo de soma zero da matriz por pesos multiplicativos.

| população | valor (Israel vence) | Israel joga | Egito joga |
|---|---|---|---|
| 5 × 3, sem busca | 12,4% | heurística CEM (94%) | GNN re-treinado (99%) |
| 6 × 5, com busca | 16,9% | PUCT em união (98%) | GNN re-treinado (99%) |
| **8 × 6, após um passo PSRO** | **17,0%** | PUCT em união (98%) | GNN re-treinado (97%) + GNN PSRO (2%) |

## Conclusões

1. **Não há teto estrutural de ~33%.** Era um oponente que mudou somado a amostras de 12
   partidas.
2. **O oponente faz parte do resultado.** Uma mudança de avaliação move uma política
   fixa de 87% para 14%, e um reajuste por CEM leva um atacante forte a 0%.
3. **A busca é limitada pelo que considera.** Um único lance doutrinário nos candidatos
   dobra o PUCT do atacante; no defensor, o prior heurístico reimporta o que o atacante
   aprendeu a explorar.
4. **O equilíbrio é propriedade de uma população.** No Nash da população o defensor
   mantém vantagem clara, com o atacante vencendo ~17%.
5. **O gargalo do atacante heurístico é a travessia**, não as baixas nem o local da
   ponte: a rede re-treinada instala a ponte em ~100% das partidas, a heurística em 40%.

## O que mudou no jogo

- **IA Busca**: Israel usa `ISR_v3` com candidatos em união; Egito usa `EGY_v2` com prior
  de política.
- **Menu da IA Neural**: `ISR_v3`, `EGY_v2` e `EGY_psro1` acrescentados, rótulos refeitos
  com números contra a heurística atual ([[Modelos disponíveis|Modelos-disponiveis]]).
- A **heurística padrão não mudou**, para não mover de novo o oponente de referência.
