# MVP - Engenharia de Dados: Campeonato Brasileiro

**Estudo para priorização de jogos do Campeonato Brasileiro na grade de uma emissora de TV**

**Aluno:** Vitor Antônio Pereira Antunes
**Sprint:** Engenharia de Dados (40530010057_20260_01), PUC-Rio

## Contexto e objetivos

O Campeonato Brasileiro da Série A é o principal produto do futebol nacional na televisão. As emissoras que detêm os direitos de transmissão precisam decidir, a cada rodada, quais partidas vão para a TV aberta e para o horário nobre. Como a receita publicitária depende da audiência, escolher o jogo errado tem custo real.

O objetivo deste trabalho é construir um pipeline de dados na nuvem (Databricks Free Edition, com Arquitetura Medalhão) que transforme o histórico de **10.647 partidas do Brasileirão (1996–2023)** em indicadores para apoiar essa decisão, usando três aproximações do interesse do público: **tradição**, **fase recente** e **quantidade de gols**.

Para isso, o trabalho busca responder às seguintes perguntas:

1. Jogar em casa aumenta a chance de vitória?
2. Qual time teve mais vitórias por temporada, e ele coincide com o líder em pontos?
3. Como evoluiu a média de gols por partida ao longo dos anos?
4. Quais times mais venceram no período completo (1996–2023)?
5. Quais times dominaram as janelas 2014–2018 e 2019–2023?
6. Em quais dias da semana e faixas de horário os jogos têm mais gols?

## Arquivos

- [MVP_Campeonato_Brasileiro_final.pdf](MVP_Campeonato_Brasileiro_final.pdf): documentação completa do projeto
- [MVP_Campeonato_Brasileiro.ipynb](MVP_Campeonato_Brasileiro.ipynb): notebook com o pipeline em PySpark

## Fonte dos dados

[Campeonato Brasileiro (Kaggle)](https://www.kaggle.com/datasets/rafaelcsouza/brasileirao)
