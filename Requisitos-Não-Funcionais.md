Descreve-se nesta seção, os requisitos não funcionais dos serviço definindo o comportamento interno do sistema de tal modo que não seja necessária interação humana para realização das tarefas a serem executadas. Em outras palavras, define-se aqui as funcionalidades que o sistema deve executar automaticamente.

<!-- ########################################################### -->
<!--                           NF001                             -->
<!-- ########################################################### -->

## [NF001] Disponibilizar serviço GraphQL

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)

A primeira especificação a ser definida é de que o serviço deve disponibilizar uma API graphQL para receber requisições HTTP de consulta, respondendo em um padrão [GraphQL](https://blog.codecasts.com.br/entendendo-o-que-%C3%A9-graphql-atrav%C3%A9s-de-exemplos-c2fa35e8bf63) de dados.

Este requisito especifica a necessidade da implementação de uma estrutura básica Django disponibilizando uma interface de acesso GraphQL.

A implementação deste requerimento resulta na disponibilidade de comunicação da API através de *queries* e *mutations*:

- **Query**:
    + Requisições de consulta que não envolvem operação de escrita por parte do *backend*. Uma entrada é recebida, processada e retornada.

- **Mutation**:
    + Requisições que envolvem a alteração de dados permanentes registrados em disco, realizando operações de escrita como criação, atualização e remoção de dados.


#### Especificação

| NF001 | Disponibilizar serviço GraphQL |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [Service] [django] [Graphql] [NF001]  |
| Sumário | O caso de uso é responsável por definir o servidor base do serviço e sua interface de acesso. |
| Pré-condições | <ul><li> Não há. </li> </ul> |
| Atores |  |
| Descrição | <ul><li>Serviço é inicializado;</li> <li>Serviço recebe requisição graphQL;</li> <li>Serviço processa requisição;</li> <li>Serviço responde de acordo com a solicitação recebida. </li></ul> |
| Alternativas |  |
| Exceções: | <ul><li>Serviço recebe requisição inválida.</li><ul> |

#### Diagrama de caso de uso

![](https://uploaddeimagens.com.br/images/002/423/298/full/NF001uc.png?1571188233)

<hr /> 

## [NF002] Disponibilizar logs

[![Generic badge](https://img.shields.io/badge/Status-not_implemented-yellow.svg)](https://shields.io/)

Para garantir a auditoria do sistema é necessária a implementação de logs que registrem os eventos corridos no sistema.

Este requisito especifica a necessidade da implementação de um registro permanente de requisições, tentativas de processamento, falhas e entregas realizadas pela plataforma.

#### Especificação

| NF002 | Disponibilizar logs |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Referência | [logging] [auditoria] [NF002]  |
| Sumário | O caso de uso é responsável por implementar logs do sistema. |
| Pré-condições | <ul><li> Sistema deve estar em execução. </li> <li> Requisição é recebida. </li> <li> Processamento é iniciado. </li> <li> Sistema entrega resposta. </li> <li> Processamento falha. </li>  </ul> |
| Atores |  |
| Descrição |  |
| Alternativas |  |
| Exceções: |  |

<hr /> 