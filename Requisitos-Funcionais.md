Nesta seção descreve-se os requisitos funcionais do serviço, definindo as funcionalidades que poderão ser realizadas por atores externos, como outros sistemas, usuários, administradores, etc.

## [RF001] Disponibilizar requisição de processamento para Sentence Segmentation

A segmentação de sentenças, é descrita pelo autor Op. cit. como o ato de fragmentar o texto separando-o em sentenças, Walker et al. (2001) comentam que esta parte do processamento é uma das primeiras etapas importantes para qualquer sistema de PLN.

[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

A API deve receber uma requisição contendo como input uma entada de texto (**string**) e fragmentar o texto em sentenças separadas, devolvendo uma lista de sentenças como resposta.

#### Especificação

| RF001 | Disponibilizar requisição de processamento para Sentence Segmentation |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [sentence segmentation] [Pre-processing] [RF001] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de sentence segmentation|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `sentenceSegmentation` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul>|
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o sentence segmentation. </li><li> Devolve lista de strings para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![](https://uploaddeimagens.com.br/images/002/437/422/original/RF001_uc.png?1571686758)

## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `sentenceSegmentation` que deve retornar a resposta processada em `response`;

![RF001 expected endpoint](https://uploaddeimagens.com.br/images/002/444/939/full/RF001_mindmap.png?1571865615)

## [RF002] Disponibilizar requisição de processamento para Word Tokenization

[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

O Word Tokenization (Tokenização de Palavras), também chamado de atomização (CARVALHO; SIMÕES, 2018), é o processo de fragmentar as sentenças em palavras isoladas (tokens), o que inclui ainda, segundo Geitgey (2018), as pontuações no texto, considerando-os da mesma forma como tokens, pois os mesmos também possuem significado. Para Trim (2013), “Naturalmente, antes que qualquer processamento de texto real seja feito, o texto precisa ser segmentado em unidades linguísticas como palavras, pontuação, números, alfanuméricos, etc. Esse processo é chamado de tokenização.” comentando também que a Tokenização é uma espécie de pré-processamento em um certo sentido, dado que esta etapa é baseada na identificação das unidades básicas a serem processadas.

#### Especificação

| RF002 | Disponibilizar requisição de processamento para Word Tokenization |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Word Tokenization] [Pre-processing] [RF002] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de word tokenization|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `wordTokenize` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o word tokenization. </li><li> Devolve lista de strings para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![RF002](https://uploaddeimagens.com.br/images/002/437/334/full/RF002_uc.png?1571685891)

## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `wordTokenize` que deve retornar a resposta processada em `response`;

![RF002 expected endpoint](https://uploaddeimagens.com.br/images/002/444/952/full/RF002_mindmap.png?1571865907)

## [RF003] Disponibilizar requisição de processamento para Part of Speech


[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

Esta etapa, de acordo com Geitgey (2018), também chamado de Etiquetação Morfossintática (CARVALHO; SIMÕES, 2018), é o processo de classificar a classe gramatical das unidades básicas (tokens). Isto é, identificar se dada unidade corresponde à um substantivo, um verbo, um adjetivo, etc. Geitgey (2018) comenta que saber esta informação é essencial para identificar o significado do contexto presente na sentença. O autor ainda salienta a importância de compreender que, a máquina na verdade não “entende” realmente o que cada palavra significa da mesma forma que os humanos entendem, mas que esta é uma técnica completamente baseada em estatística, baseando-se em similaridades presentes em sentenças e palavras anteriormente classificadas.

#### Especificação

| RF003 | Disponibilizar requisição de processamento para Part of Speech |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Part of Speech] [Pre-processing] [RF003] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de part of speech |
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `partOfSpeech` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o part of speech. </li><li> Devolve lista de strings para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![RF003](https://uploaddeimagens.com.br/images/002/437/542/full/RF003_uc.png?1571688169)

## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

![RF003 expected endpoint](https://uploaddeimagens.com.br/images/002/473/725/full/RF003_mindmap.png?1572640688)

`nonTokenizedText` deve ser um filtro **String** a ser passado para a requisição `partOfSpeech` que deve retornar a resposta em uma lista de listas;

`tokenizedText` deve ser um filtro **List** contendo o texto ja atomizado, ou seja, uma lista de palavras a serem fornecidas para `partOfSpeech` que retorna a resposta em uma lista de listas.

- Somente um dos filtros deve ser fornecido e não ambos ao mesmo tempo.
- Um dos dois filtros deve ser fornecido na requisição.

## [RF004] Disponibilizar requisição de processamento para Text Lemmatization


[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

De acordo com o autor Op. cit. o processo de Lemmatization (Lematização) consiste em identificar a forma mais básica de cada palavra contida na sentença, esta forma básica é chamada lemma.

> A lematização sintetiza, dentro de si, um reconhecimento da variação morfológica da unidade reconhecida como tal e também das suas combinatórias sintáticas. Essas combinatórias tendem a ser explicitadas no espaço do verbete destinado a exemplos, abonações e também no segmento tradicionalmente reservado às locuções em que a palavra lematizada participe, usualmente apresentadas como subverbetes de um verbete principal. (BEVILACQUA; FINATTO, 2006)

O processo de Lematização facilita a classificação por similaridade de unidades básicas para compreensão do contexto. De acordo com Geitgey (2018) esta tarefa é comumente realizada através de tabelas de consultas das formas de palavras do lema baseando-se em sua classe gramatical.

#### Especificação

| RF004 | Disponibilizar requisição de processamento para Text Lemmatization |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Text Lemmatization] [Pre-processing] [RF004] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Text lemmatization |
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `Lemmatize` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o Lemming do texto. </li><li> Devolve string para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF004](https://uploaddeimagens.com.br/images/002/437/611/full/RF004_uc.png?1571689025)


## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `Lemmatize` que deve retornar a resposta processada em `response`;

![RF004 expected endpoint](https://uploaddeimagens.com.br/images/002/444/984/full/RF004_mindmap.png?1571866503)

## [RF005] Disponibilizar requisição de processamento para Stop Words


[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

Os Stop Words (Palavras Vazias), de acordo com Macedo (2018), “são palavras comuns que normalmente não contribuem para o significado de uma frase”, dentre estas pode-se citar “o”, “a”, “um”, “em”, dentre outras muitas unidades básicas. De acordo com Geitgey (2018), ao aplicar estatística em textos, estas palavras são responsáveis por causar muito ruído (noise) na informação, pois as mesmas frequentemente aparecem com mais facilidade podendo comprometer a qualidade da análise.

#### Especificação

| RF005 | Disponibilizar requisição de processamento para Stop Words |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Stop Words] [Pre-processing] [RF005] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de remoção de Stop Words |
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `removeStopWords` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza a remoção de stop words. </li><li> Devolve string para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF005](https://uploaddeimagens.com.br/images/002/437/680/original/RF005_uc.png?1571690086)

## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `removeStopWords` que deve retornar a resposta processada em `response`;

`algorithm` é um filtro opcional que permite ao cliente selecionar qual framework irá disponibilizar o algoritmo de processamento para a requisição. O Filtro é um campo do tipo **enum** que deve disponibilizar dois valores: `NLTK` para utilizar o algoritmo da biblioteca NLTK e `SPACY` para utilizar o algoritmo da biblioteca spacy. Por padrão, em caso de não escolha, será utilizado o algoritmo da bilbioteca NLTK.

![RF005 expected endpoint](https://uploaddeimagens.com.br/images/002/493/468/full/RF005_mindmap.png?1573253093)

## [RF006] Disponibilizar requisição de processamento para Dependency Parsing


[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


`TODO`: ATUALIZAR DIAGRAMAS

#### Descrição

Esta etapa, segundo Geitgey (2018) consiste em identificar como as palavras contida na sentença relacionam-se entre si. Estabelecendo como objetivo a elaboração de uma árvore (grafo) que atribui uma unidade básica principal, ou raiz, para cada outra palavra existente na sentença, sendo esta unidade raiz o verbo principal da sentença.

> Abordagens baseadas em dependência para análise sintática assumem que a estrutura sintática de uma sentença pode ser analisada em termos de relações de dependência binária entre as unidades léxicas, unidades que no caso mais simples são tomadas para corresponder diretamente aos tokens da sentença. É muito natural representar essa estrutura por um grafo direcionado, com vértices representando tokens de entrada e arestas representando relações de dependência. (BALLESTEROS; NIVRE, 2012)

Esta etapa apresenta uma tarefa de alta complexidade dado que muitas palavras podem ser ambíguas e ocasionalmente gerar erros dependendo do contexto em que estão inseridas, necessitando uma implementação delicada dos algoritmos ou ainda, a utilização de algoritmos já existentes para execução do processamento desta etapa.

#### Especificação

| RF006 | Disponibilizar requisição de processamento para Dependecy Parsing |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Dependency Parsing] [Processing] [RF006] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Deoendency Parsing |
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `dependencyParse` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o dependecy parsing. </li><li> Devolve string para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![RF006](https://uploaddeimagens.com.br/images/002/437/856/full/RF006_uc.png?1571694571)


## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `dependencyParse` que deve retornar a resposta processada em `response`;

![RF006 expected endpoint](https://uploaddeimagens.com.br/images/002/444/994/full/RF006_mindmap.png?1571866984)

## [RF007] Disponibilizar requisição de processamento para Named Entity Recognition


[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)

> TODO: Remodelar diagramas

#### Descrição

De acordo com Geitgey (2018), o objetivo desta etapa consiste em identificar e classificar os substantivos que identificam conceitos presentes no mundo real. O autor cita alguns elementos que estes sistemas comumente classificam:

Nomes de pessoas;
Nomes de empresas;
Localizações Geográficas;
Nomes de Produtos;
Datas e horas;
Quantidades monetárias;
Nomes de eventos;
Para Derczynski et al. (2015) esta tarefa representa uma das principais tarefas de extração de informações. Banerjee (2018) define Named Entity Recognition como:

extração de entidade classifica as entidades nomeadas que estão presentes em um texto em categorias predefinidas como “indivíduos”, “empresas”, “lugares”, “organização”, “cidades”, “datas”, “terminologias de produtos” etc. riqueza de conhecimento semântico para o seu conteúdo e ajuda você a entender prontamente o assunto de qualquer texto. (BANERJEE, 2018)
O autor Op. cit. ainda destaca alguns exemplos de caso de uso desta tarefa, como a classificação de conteúdo para algoritmos de busca eficiente e suporte ao usuário.


#### Especificação

| RF007 | Disponibilizar requisição de processamento para Named Entity Recognition |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Named Entity Recognition] [Processing] [RF007] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Named Entity Recognition |
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `namedEntity` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o Named Entity Recognition. </li><li> Devolve string para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF007](https://uploaddeimagens.com.br/images/002/437/889/full/RF007.png?1571695557)

## Diagrama de Mapa Mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `namedEntity` que deve retornar a resposta processada em `response`;

![RF007 expected endpoint](https://uploaddeimagens.com.br/images/002/445/002/full/RF007_mindmap.png?1571867295)

## [RF008] Disponibilizar requisição de processamento para Named Entity Recognition


[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


#### Descrição

Coreference Resolution (Resolução de Correferência) é a última tarefa mencionada por Geitgey (2018), também citada pelo mesmo como uma das mais difíceis etapas de ser implementada no PLN. Salientando que apesar dos avanços na evolução dos algoritmos de Deep Learning, as técnicas utilizadas para esta tarefa são mais precisas, porém não tão perfeitas. Ela consiste em mapear pronomes a seus objetos através das sentenças.

> Resolução de núcleo de frase nominal (ou simplesmente resolução de correferência) é o problema de identificar todas as frases nominais (NPs) que se referem à mesma entidade em um texto. O problema da resolução de correferência é fundamental no campo do processamento de linguagem natural (PLN) devido à sua utilidade para outras tarefas de PLN[...]. (STOYANOV et al., 2010)

Um exemplo que ilustra esta tarefa pode ser descrito através da seguinte frase: “Joãozinho é um garoto levado, ele não respeita os mais velhos”, o objetivo do algoritmo é identificar que “ele” refere-se à “Joãozinho”.

#### Especificação

| RF008 | Disponibilizar requisição de processamento para Coreference Resolution |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Coreference Resolution] [Processing] [RF008] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Coreference Resolution|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `coreferenceResolution` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o Coreference Resolution. </li><li> Devolve string para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF008](https://uploaddeimagens.com.br/images/002/437/909/full/RF008_uc.png?1571696204)

## Diagrama de mapa mental


O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `coreferenceResolution` que deve retornar a resposta processada em `response`;

![RF008 expected endpoint](https://uploaddeimagens.com.br/images/002/445/015/full/RF008_mindmap.png?1571867626)


## [RF009] Disponibilizar requisição de processamento para Word Polarity

[![Generic badge](https://img.shields.io/badge/Status-implemented-green.svg)](https://shields.io/)


#### Descrição

Word Polarity é um cálculo aplicado sobre uma ou mais palavras para identificar a polaridade da(s) mesma(s). O polarizador identifica através de um algoritmo léxico se a palavra analisada é **positiva**, **negativa** ou **neutra**, retornando para cada palavra fornecida, um valor entre -1 e 1.

#### Especificação

| RF009 | Disponibilizar requisição de processamento para Word Polarity |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Word Polarity] [Sentiment Analisys] [RF009] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Word Polarity|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `wordPolarity` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe uma lista de palavras </li> <li> Realiza a polarização de cada palavra da lista. </li><li> Devolve uma lista de **float** para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF009 use case](https://uploaddeimagens.com.br/images/002/445/043/full/RF009_usecasde.png?1571868659)

## Diagrama de mapa mental


O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`wordList` deve ser um filtro **List** a ser passado para a requisição `wordPolarity` que deve retornar a resposta processada no formato de duas respostas optativas, que são  `word` e `polarity` respectivamente, trazendo, a palavra processada e sua polaridade;

![](https://i.ibb.co/m9YmB17/word-Polarity.png)

## [RF010] Disponibilizar requisição de processamento para Text Classifier

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


#### Descrição

Text Classifier é um cálculo de Word Polarity aplicado sobre umum texto. O polarizador identifica através de um algoritmo léxico se o texto analisadao é **positivo**, **negativo** ou **neutro**, retornando um valor entre -1 e 1.

#### Especificação

| RF010 | Disponibilizar requisição de processamento para Text Classifier |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Text Classifier] [Sentiment Analisys] [RF010] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Text Classifier|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `textClassify` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe um texto </li> <li> Realiza a polarização ddo texto. </li><li> Devolve um **float** para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li><li>Execução de word polarity</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RF010 usecase](https://uploaddeimagens.com.br/images/002/451/348/full/RF010_uc.png?1572021949)

## Diagrama de mapa mental

O diagrama de mapa mental a seguir representa a requisição a ser recebida.

`text` deve ser um filtro **String** a ser passado para a requisição `textClassify` que deve retornar a resposta processada em `response`;

![RF010 expected request](https://uploaddeimagens.com.br/images/002/451/351/full/RF010_mindmap.png?1572022110)

## [RF011] Disponibilizar requisição de processamento para Word Offense Level

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


#### Descrição

Word Offense Level analisa uma ou mais palavras que, através de um dicionário léxico identifica cada palavra como sendo ou não uma palavra de cunho ofensivo.

#### Especificação

| RF011 | Disponibilizar requisição de processamento para Word Offense Level |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Word Offense Level] [Sentiment Analisys] [RF011] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Word Offense Level|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `wordOffenseLevel` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe uma lista de palavras </li> <li> Realiza a análise das palavras. </li><li> Devolve uma **list** de **float** para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li><li>Execução de Text Offense Level</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![RF011 usecase](https://uploaddeimagens.com.br/images/002/453/155/full/RF010_uc.png?1572041858)

## Diagrama de mapa mental

![RF011 expected endpoint](https://uploaddeimagens.com.br/images/002/453/159/full/RF011_mindmap.png?1572041942)

## [RF012] Disponibilizar requisição de processamento para Text Offense Level

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


#### Descrição

Text Offense Level analisa um texto que, através de um dicionário léxico identifica cada palavra como sendo ou não uma palavra de cunho ofensivo e calcula uma soma para representar o texto como ofensivo ou não.

#### Especificação

| RF012 | Disponibilizar requisição de processamento para Text Offense Level |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Text Offense Level] [Sentiment Analisys] [RF012] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de Text Offense Level|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `textOffenseLevel` </li></ul> |
| Atores | <ul><li>Client</li><li>LISA</li></ul> |
| Descrição | <ul><li> API recebe uma entrada de texto </li> <li> Realiza a análise das palavras. </li><li> Devolve um **float** para o client. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li><li>Execução de Word Offense Level</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |

## Diagrama de caso de uso

![RD012 usecase](https://uploaddeimagens.com.br/images/002/453/165/full/RF012_usecase.png?1572042286)

## Diagrama de mapa mental

![RF012 expected endpoint](https://uploaddeimagens.com.br/images/002/453/167/full/RF012_mindmap.png?1572042337)