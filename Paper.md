# Paper

**Reinforcement Learning in an Asymmetric, Perfect-Information Historical Wargame: The
Yom Kippur War**

Renato Vicente — Department of Applied Mathematics, Institute of Mathematics,
Statistics and Computer Science, University of São Paulo.

- PDF: [`paper/paper.pdf`](https://github.com/renatovicente/yom-kippur-game/blob/main/paper/paper.pdf)
  (13 páginas, estilo oficial NeurIPS 2025, opção `preprint`)
- Fonte: [`paper/paper.tex`](https://github.com/renatovicente/yom-kippur-game/blob/main/paper/paper.tex)
- Versão em português: [`PAPER.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/PAPER.md)

## Resumo

Estudo de caso completo de RL num wargame hexagonal histórico, reconstruído
digitalmente a partir dos componentes originais. O jogo tem informação perfeita, acaso
restrito aos dados de combate (2d6), episódios curtos e forte assimetria entre um
atacante que precisa encadear uma operação anfíbia de longo alcance e um defensor
reativo. O estudo treina políticas PPO com MLP, CNN e GNN, acrescenta busca PUCT com
valor aprendido, um laço AlphaZero e abstração temporal com um estrategista LLM.

Uma auditoria posterior da avaliação **inverte a principal conclusão negativa**: o
aparente teto de 33% do atacante era um artefato de um oponente que mudou e de amostras
de 12 partidas. Re-treinado contra o defensor atual, o atacante vence 87%; incluir o
lance heurístico entre os candidatos do PUCT leva a busca de 23,5% para 55%. Todo agente
treinado contra um único oponente, porém, é explorável, e o jogo é resumido pelo
**equilíbrio de Nash de uma população** de oito atacantes e seis defensores, em que o
atacante vence 17%.

## Compilar

```bash
tectonic paper/paper.tex
```

O estilo `paper/neurips_2025.sty` está no repositório. A primeira linha de pacotes
controla o modo:

| modo | linha |
|---|---|
| preprint (atual) | `\usepackage[preprint]{neurips_2025}` |
| submissão anônima, com números de linha | `\usepackage{neurips_2025}` |
| versão aceita | `\usepackage[final]{neurips_2025}` |

A submissão anônima tem limite de 9 páginas de texto principal.
