# Regras do jogo

Resumo das regras implementadas no motor. A versão completa, com a numeração das regras
originais, está em [`REGRAS.md`](https://github.com/renatovicente/yom-kippur-game/blob/main/REGRAS.md).

## Contexto

Outubro de 1973. Depois da travessia egípcia do Canal de Suez, Israel contra-ataca e
tenta atravessar o canal na direção oposta, perto do Grande Lago Amargo, para destruir
as bases de mísseis antiaéreos (SAM) e ameaçar a retaguarda egípcia.

## Material

- **Tabuleiro** de 538 hexágonos (grade flat-top, colunas 01–25), 7 tipos de terreno,
  estradas, o Canal de Suez, os lagos e o canal de água doce, que corre **entre** os
  hexágonos (como aresta).
- **45 unidades**: 24 egípcias e 21 israelenses, com valores de ataque e defesa na face
  intacta e na face com baixas.

## Sequência

- **6 rodadas**, cada uma com **8 fases**: movimentação, designação de ataques,
  cobertura defensiva e resolução, primeiro Israel, depois Egito.
- **Israel** entra pelo leste, pelas casas **2505** e **1922**, em fila.
- O **Egito** começa no tabuleiro e recebe reforços ao longo da partida.

## Movimento e engajamento

- Cada unidade tem pontos de movimento; o terreno e as estradas mudam o custo.
- Atravessar o canal de água doce custa +3, exceto nas pontes de estrada.
- **Zonas de engajamento**: entrar adjacente a um inimigo para o movimento, e o combate
  entre unidades engajadas é **obrigatório**.

## A ponte de engenharia

- A ponte está **instalada** quando a unidade de **engenharia** israelense ocupa uma casa
  da margem leste adjacente ao Canal de Suez, entre o Grande Lago Amargo e o Lago
  Tinsah, e não adjacente aos lagos.
- Passar pela ponte custa 1 ponto de movimento. A engenharia não cruza o canal; se ela
  se mover, recuar ou for eliminada, **a ponte deixa de existir**.
- Com a ponte de pé, Israel recebe na rodada seguinte 3 batalhões de tanques e 3 de
  transportes blindados, que entram pela casa 2505.
- Por isso a defesa egípcia tenta caçar a engenharia.

O **Egito** recebe reforços nas rodadas 3, 4 e 5, que entram por 1201, 0621 ou 0722.

## Combate

1. Soma-se a força dos atacantes e a dos defensores, com bônus de terreno e artilharia
   (barragem do atacante, cobertura do defensor).
2. A razão de forças define uma **coluna** de −2 a +2.
3. Lançam-se **2d6** na Tabela de Efeitos de Combate: eliminação, recuo, baixas ou
   avanço, para o atacante ou para o defensor.
4. Unidades feridas viram a peça; a segunda baixa elimina a unidade.
5. As bases **SAM** podem ser destruídas ou capturadas.

## Vitória

Objetivos israelenses, avaliados no fim da rodada 6:

1. destruir ou capturar **todas as bases SAM**;
2. controlar as duas entradas de **Ismaília** (0803 e 1202);
3. controlar uma entrada de **Fahid** (0621 ou 0722).

"Controlar" é ter unidade na casa ou ser o único lado com unidades adjacentes a ela.

| resultado | condição |
|---|---|
| decisiva israelense | os três objetivos |
| decisiva egípcia | Israel sem vitória decisiva **e** com mais unidades perdidas do que unidades na margem oeste |
| parcial israelense | exatamente dois objetivos |
| parcial egípcia | nenhum objetivo **e** uma estrada Fahid–Ismaília desimpedida |
| marginal israelense | exatamente um objetivo |
| marginal egípcia | nenhum objetivo |

A precedência segue a ordem da tabela. O ambiente de RL traduz o resultado em
recompensa terminal: decisiva ±1,0, parcial ±0,6, marginal ±0,3.

## Fidelidade e simplificações

- O terreno foi extraído do scan original por classificação de cores e revisado à mão.
- A rendição antecipada **não** foi implementada; as partidas vão até a rodada 6.
- O motor é coberto por 78 testes e 133 verificações de conformidade às regras
  ([[Arquitetura do código|Arquitetura-do-codigo]]).
