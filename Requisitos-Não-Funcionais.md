Descreve-se nesta seção, os requisitos não funcionais dos serviço definindo o comportamento interno do sistema de tal modo que não seja necessária interação humana para realização das tarefas a serem executadas. Em outras palavras, define-se aqui as funcionalidades que o sistema deve executar automaticamente.

<!-- ########################################################### -->
<!--                           NF001                             -->
<!-- ########################################################### -->

## [NF001] Disponibilizar serviço GraphQL

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)

A primeira especificação a ser definida é de que o serviço deve disponibilizar uma API graphQL para receber requisições HTTP de consulta, respondendo em um padrão [GraphQL](https://blog.codecasts.com.br/entendendo-o-que-%C3%A9-graphql-atrav%C3%A9s-de-exemplos-c2fa35e8bf63) de dados.

Este requisito especifica a necessidade da implementação de uma estrutura básica Django disponibilizando uma interface de acesso GraphQL.

#### Especificação

| NF001 | Disponibilizar serviço GraphQL |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Service] [django] [Graphql] [NF001]  |
| Sumário | O caso de uso é responsável por definir o servidor base do serviço e sua interface de acesso. |
| Pré-condições | <ul><li> Não há. </li> </ul> |
| Atores |  |
| Descrição | <ul><li>Serviço é inicializado;</li> <li>Serviço recebe requisição graphQL;</li> <li>Serviço responde de acordo com a solicitação recebida. </li></ul> |
| Alternativas |  |
| Exceções: | <ul><li>Serviço recebe requisição inválida.</li><ul> |

#### Diagrama de caso de uso


<hr /> 
