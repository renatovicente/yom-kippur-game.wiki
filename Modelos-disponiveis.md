# Modelos disponíveis

Os modelos exportados ficam em `web/models/`, e o menu da **IA Neural** é lido de
`web/models/manifest.json`. As porcentagens são contra a heurística **atual** (com
expectimax), salvo indicação.

## Israel (atacante)

| arquivo | arquitetura | descrição |
|---|---|---|
| `ISR_v3.json` | MLP | re-treinado contra o defensor atual; 90% contra a heurística, mas explorável por defensores neurais. Também é o valor da **IA Busca** de Israel |
| `ISR_selfplay.json` | MLP | self-play em liga; 20% contra a heurística |
| `ISR.json` | MLP | Fase A; 14% contra a heurística atual, 87% contra a de pesos fixos |

## Egito (defensor)

| arquivo | arquitetura | descrição |
|---|---|---|
| `EGY_v2.json` | GNN | re-treinado; **defensor de equilíbrio** (o melhor atacante conhecido faz 17%). Também é o valor da **IA Busca** do Egito |
| `EGY_psro1.json` | GNN | melhor resposta do passo PSRO; anula a heurística otimizada de Israel |
| `EGY_gnn.json` | GNN | Fase A; 87% contra a heurística |
| `EGY.json` | MLP | Fase A; 100% contra a heurística |

## Acrescentar um modelo

1. Treine e escolha o checkpoint pela arena, não pelas avaliações internas do treino
   ([[Revisita da avaliação|Revisita-da-avaliacao]]).
2. Exporte com política e valor:

   ```bash
   python3 rl/export_ckpt.py rl/runs/<run>/ckpt_0030.pt web/models/<nome>.json mlp
   ```

3. Acrescente uma entrada em `web/models/manifest.json`:

   ```json
   { "id": "meu_modelo", "nome": "Descrição — X% vs heurística", "arch": "mlp", "url": "models/<nome>.json" }
   ```

4. Confira a paridade (`node rl/test-parity.mjs`) e abra o jogo pelo servidor local.

Os modelos MLP têm ~15 MB; os GNN, ~25 KB.
