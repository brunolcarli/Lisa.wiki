Nesta seção descreve-se os requisitos funcionais do serviço, definindo as funcionalidades que poderão ser realizadas por atores externos, como outros sistemas, usuários, administradores, etc.

## [RF001] Disponibilizar requisição de processamento para Sentence Segmentation

A segmentação de sentenças, é descrita pelo autor Op. cit. como o ato de fragmentar o texto separando-o em sentenças, Walker et al. (2001) comentam que esta parte do processamento é uma das primeiras etapas importantes para qualquer sistema de PLN.

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)


#### Descrição

A API deve receber uma requisição contendo como input uma entada de texto (**string**) e fragmentar o texto em sentenças separadas, devolvendo uma lista de sentenças como resposta.

#### Especificação

| RF001 | Disponibilizar requisição de processamento para Sentence Segmentation |
|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [sentence segmentation] [RF001] |
| Sumário | O caso de uso é responsável pela requisição ao endpoint para o processamento de sentence segmentation|
| Pré-condições | <ul><li>API deve estar rodando</li><li>API recebe query `sentenceSegmentation` </li></ul> |
| Atores | Atores envolvidos |
| Descrição | <ul><li> API recebe entrada de texo </li> <li> Realiza o sentence segmentation. </li><li> Devolve lista de strings para. </li></ul>  |
| Alternativas | <ul><li>Execução através do pipeline</li></ul> |
| Exceções: | <ul><li>Servidor do serviço está inoperante;</li><ul> |


## Diagrama de caso de uso

![](https://uploaddeimagens.com.br/images/002/432/507/full/RF001_uc.png?1571433031)


