# Como jogar

## Rodar localmente

Requisito: **Python 3**, usado só como servidor de arquivos estáticos (já vem no macOS
e na maioria das distribuições Linux). Não há build nem dependências de JavaScript.

```bash
git clone https://github.com/renatovicente/yom-kippur-game.git
cd yom-kippur-game
./run-local.sh            # serve web/ e abre http://localhost:8080
./run-local.sh 9000       # porta alternativa
```

Sem o script, o equivalente é:

```bash
cd web && python3 -m http.server 8080
```

e abrir `http://localhost:8080` no navegador.

> **Não abra `web/index.html` direto do disco** (`file://`). O navegador bloqueia o
> `fetch` dos modelos neurais e as opções **IA Neural** e **IA Busca** deixam de
> funcionar. A heurística e o jogo entre humanos funcionam, mas use o servidor.

## Escolher quem joga

Na tela inicial, **Israel** e **Egito** são configurados de forma independente:

| opção | o que é | tempo por jogada |
|---|---|---|
| **Humano** | você joga pelo navegador | — |
| **IA Heurística** | doutrina por alvos + pontuação de lances ([[IA heurística|IA-heuristica]]) | instantâneo |
| **IA Neural** | política treinada por RL; o modelo é escolhido numa lista ([[Modelos disponíveis|Modelos-disponiveis]]) | instantâneo |
| **IA Busca** | busca PUCT guiada por rede neural, a IA mais forte ([[Busca PUCT e AlphaZero|Busca-PUCT-e-AlphaZero]]) | alguns segundos |

Combinações úteis:

- **Humano × Humano** no mesmo computador;
- **Humano × IA**, jogando de Israel ou do Egito;
- **IA × IA** para assistir a uma partida. O modo passo a passo mostra cada lance e
  destaca no tabuleiro os hexágonos envolvidos em cada combate.

Para o adversário mais forte, escolha **IA Busca** no lado da máquina. Ela usa os
agentes de equilíbrio da população: Israel joga o modelo `ISR_v3` com candidatos em
união, o Egito joga o GNN re-treinado `EGY_v2`.

## Durante a partida

- O botão de **instruções** mostra cada peça dos dois lados e o significado dos
  números, o contexto histórico, os pontos de entrada e os reforços.
- Cada rodada tem 8 fases (movimentação, designação de ataques, cobertura defensiva e
  resolução, primeiro Israel, depois Egito). O combate é obrigatório: terminar o
  movimento adjacente a um inimigo compromete a unidade a atacá-lo.
- A partida vai até a rodada 6; a vitória é avaliada no fim ([[Regras do jogo|Regras-do-jogo]]).

## Problemas comuns

| sintoma | causa provável | solução |
|---|---|---|
| IA Neural/Busca não carregam | página aberta via `file://` | rodar `./run-local.sh` |
| porta 8080 ocupada | outro servidor local | `./run-local.sh 9000` |
| IA Busca demora | 48 simulações por microdecisão, no navegador | é esperado; use IA Neural para partidas rápidas |
| modelo não aparece na lista | `web/models/manifest.json` sem a entrada | ver [[Modelos disponíveis|Modelos-disponiveis]] |
