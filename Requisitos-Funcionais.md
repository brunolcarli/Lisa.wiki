Nesta seção descreve-se os requisitos funcionais do serviço, definindo as funcionalidades que poderão ser realizadas por atores externos, como outros sistemas, usuários, administradores, etc.

## [RF001] Disponibilizar requisição de processamento para Sentence Segmentation

A segmentação de sentenças, é descrita pelo autor Op. cit. como o ato de fragmentar o texto separando-o em sentenças, Walker et al. (2001) comentam que esta parte do processamento é uma das primeiras etapas importantes para qualquer sistema de PLN.

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)
Sentence Segmentation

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

## [RF002] Disponibilizar requisição de processamento para Word Tokenization

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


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

## [RF003] Disponibilizar requisição de processamento para Part of Speech


[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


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
