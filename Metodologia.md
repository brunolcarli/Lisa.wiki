<table align="center"><tr><td align="center" width="9999">

<img src="http://pa1.narvii.com/6859/d96dc09f0b90eeaa449ea01516c6dfd9e153921b_00.gif" align="center" width="300" alt="Project icon">

# Metodologia

</td></tr>

</table>    

## Processo de desenvolvimento

O modelo de processo de desenvolvimento utilizado será a prototipação, que de acordo com Pressman (2010, p. 35) “capacita o desenvolvedor a criar um modelo do software que será implementado”, descrevendo ainda que:

> O projeto rápido concentra-se na representação daqueles aspectos do software que serão visíveis ao usuário (isto é, abordagens de entrada e formatos de saída). O projeto rápido leva a construção de um protótipo que é avaliado pelo cliente/usuário e é usado para refinar os requisitos para o software a ser desenvolvido. Um processo de iteração ocorre quando é feita uma “sintonia fina” do protótipo para satisfazer as necessidades do cliente, capacitando, ao mesmo tempo, o desenvolvedor a compreender melhor aquilo que precisa ser feito. (PRESSMAN, 2010; p. 36)

Pressman (2010) apresenta uma imagem (Figura 1) refletindo o processo iterativo da prototipação:

<table align="center"><tr><td align="center" width="9999">

Figura 1: Prototipação


<img src="https://camo.githubusercontent.com/7f061d83cbd3c2fe66f7929a5e443e10614aa5c4/687474703a2f2f73332e616d617a6f6e6177732e636f6d2f6d61676f6f2f41424141414269564d41412d39392e706e67" align="center" width="300" alt="Project icon">

Fonte: Pressman (2010, p. 36)

</td></tr>
</table>

A mesma figura pode ser adaptada para as finalidades deste projeto:

<table align="center"><tr><td align="center" width="9999">

Figura 2: Modelo de prototipação adaptado ao projeto.

<img src="https://uploaddeimagens.com.br/images/002/410/465/full/Captura_de_tela_de_2019-10-10_14-25-49.png?1570728389" align="center" width="300" alt="Project icon">

Fonte: O autor.
</td></tr>
</table>


O Quadro 1 apresentado abaixo descreve as etapas presentes no processo iterativo de desenvolvimento, identificados na Figura 2 disponibilizada anteriormente:

<table align="center"><tr><td align="center" width="9999">

Quadro 1 - Atividades para Construção de Projeto de Software



| **Atividade**                        | **Artefatos Resultantes**                                                                                                                                                                                                               |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Engenharia de Requisitos e modelagem | <ul><li>Levantamento de requisitos funcionais e não-funcionais;</li><li>arquitetura do sistema;</li><li>Mapas mentais;</li></ul>                                                                                                        |
| Projeto Rápido                       | <ul><li>diagrama de caso de uso;</li><li>Diagrama de classes</li><li>Diagramas de sequência;</li><li>Diagramas de atividade;</li><li> Modelo para banco de dados;</li></ul>                                                              |
| Construção do protótipo              | <ul><li>Código Fonte;</li><li>Serviço demo rodando em servidor de desenvolvimento;</li></ul>                                                                                                                                            |
| Avaliação e Testes                   | <ul><li>Levantamento de tarefas a serem corrigidas;</li><li>Levantamento de tarefas faltantes a serem implementadas;</li><li>Levantamento de funcionalidades que podem ser modificadas;</li><li>módulos de teste de software;</li></ul> |
| Refinamento do protótipo             | <ul><li>Serviço rodando em servidor de homologação;</li></ul>                                                                                                                                                                           |


Fonte: O autor.
</td></tr>
</table>

A entrega final do projeto entregará o protótipo definitivo versionado a partir de uma release e disponível em um servidor de produção. Projetar as estruturas necessárias envolve todo um processo de desenvolvimento de software do qual os métodos, de acordo com Pressman (2010, p.31), nos proporcionam as formas de como fazer o software, através de um conjunto de tarefas e ferramentas que desde o planejamento, análise de requisitos, arquitetura de programas e algoritmos de processamento, codificação, testes, manutenção, entre outras tarefas.

Para implementação dos algoritmos e montagem dos dicionários léxicos serão utilizados dados disponibilizados nos datasets de léxicos polarizados em português, encontrados nos portais WordnetAffctBr (Pasqualotti e Vieira, 2008) contendo 290 entradas,  SentiLex (Silva et al., 2012) contendo 82.347 entradas e Onto.PT (Oliveira; Gomes 2014) contendo 10.318 entradas. Como dicionário de palavras a API do dicionário-aberto (SIMÕES; FARINHA; GOMES, 2009) será utilizada de suporte. Esta premissa de classificação pode ser corroborada por Devika, Sunitha e Amal (2016) quando mencionam:

> Análise de sentimento é o processo de detectar a polaridade contextual do texto. Determina se determinado texto é positivo, negativo ou neutro. Também é chamado de mineração de opinião, uma vez que deriva a opinião ou atitude do orador. (PANG; LEE; VAITHYANATHAN, 2002)

## Cronograma

O cronograma abaixo define as tarefas iterativamente como no modelo especificado para o processo de desenvolvimento, apresentando um total de três iterações onde, no final da terceira iteração prevista para a segunda metade do mês de Junho de 2020 será a entrega do produto de software como serviço, hospedado em um servidor de produção e podendo ser acessada através da internet.

| **Atividades**                 | Out 1 | Out 2 | Nov 1 | Nov 2 | Dez 1 | Dez 2 | Jan 1 | Jan 2 | Fev 1 | Fev 2 | Mar 1 | Mar 2  | Abr 1 | Abr 2 | Mai 1 | Mai 2 | Jun 1 | Jun 2 |
|--------------------------------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|--------|-------|-------|-------|-------|-------|-------|
| Engenharia de Requisitos       |   x   |   x   |   x   |       |       |       |   x   |   x   |       |       |       |    x   |   x   |       |       |       |       |       |
| Prototipação                   |       |       |   x   |       |       |       |       |   x   |   x   |       |       |        |   x   |   x   |       |       |       |       |
| Implantação do serviço DEV     |       |       |   x   |   x   |       |       |       |       |   x   |   x   |       |        |       |   x   |   x   |       |       |       |
| Validação                      |       |       |       |   x   |       |       |       |       |       |   x   |       |        |       |       |   x   |       |       |       |
| Testes                         |       |       |       |   x   |   x   |       |       |       |       |   x   |   x   |        |       |       |   x   |   x   |       |       |
| Refinamento do protótipo       |       |       |       |       |   x   |   x   |       |       |       |       |   x   |    x   |       |       |       |   x   |   x   |       |
| Implantação do serviço HOMOLOG |       |       |       |       |       |   x   |       |       |       |       |       |    x   |       |       |       |       |   x   |       |
| Implantação do serviço PROD    |       |       |       |       |       |       |       |       |       |       |       |        |       |       |       |       |       |   x   |