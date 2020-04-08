<!-- ############################################################################# -->
<!--                                  Capa                                         -->
<!-- ############################################################################# -->

<table align="center"><tr><td align="center" width="9999">
<img src="http://www.supercoloring.com/sites/default/files/styles/how_to_draw_medium/public/htd/2015/09/lisa-simpson-6-how-to-draw.png" align="center" width="170" alt="Project icon">


### LISA - Arquitetura do serviço

Esta seção pretende descrever as bases arquiteturais do funcionamento do serviço de uma forma global.

</td></tr>

</table>

De uma forma geral o sistema será uma plataforma web que receberá requisições http entre um cliente e um servidor.
No caso, os clients são interfaces que enviam requisições ao servidor, esta é a camada de usuário, sendo elas aplicações móveis em smartphones, aplicações Desktop, um website, etc.
O servidor disponibilizará uma API (Application Programming Interface) que fará a validação dos das requisições recebidas e processará a informação nos serviços e aplicações no backend.

O diagrama de caso de uso abaixo representa, de forma simplificada, a interação entre cliente e servidor utilizada, onde um cliente, que pode ser qualquer tipo de interface ou sistema, realiza uma requisição http para a API, que processa a requisição e devolve para o cliente.

![Simple architecture representation](https://uploaddeimagens.com.br/images/002/453/202/full/simple_arch_uc.png?1572043178)

### GraphQl

O serializador utilizado para receber e entregar as requisições será o [GraphQL](https://graphql.org/), disponibilizando dois formatos de acesso à API:

- **Query**:
    + Queries são utilizadas, formalmente para realizar consultas, ou ainda, operações de **leitura**, através de uma requisição do tipo `POST`.

- **Mutation**:
    + Mutations são utilizadas para envio de requisições que pretendem atuar com operações de **escrita**, como a criação, alteração ou deleção de elementos registrados no banco de dados do servidor. Assim como as *queries*, as *mutations* devem ser enviadas em uma requisição do tipo `POST`.

O processamento das requisições poderá operar sobre dados salvos no banco de dados ou simplesmente realizar um processamento de dados e retornar a resposta para o cliente. O processamento é, em sua essência, o processamento de texto que, no escopo deste projeto pode ser dividido em:

- **Processamento de Linguagem Natural**:
    + Aplica os algoritmos de PLN sobre a entrada fornecida.

- **Análise de Sentimentos**:
    + Aplica os algoritmos de análise de sentimentos sobre a entrada fornecida.

De uma forma geral, o sistema pode ser, simplificadamente, representado pelo diagrama de caso de uso abaixo:

![Global Use Case](https://uploaddeimagens.com.br/images/002/453/220/full/Global_usecase.png?1572043966)

Os endpoints disponibilizados pela API podem ser representados pelo diagrama de mapa mental a seguir:

![Expected endpoints](https://uploaddeimagens.com.br/images/002/473/737/original/enpoints_mindmap.png?1572641141)

# Arquitetura de pipelines

As consultas de pipelines permitirão a execução encadeada de operações de processamento de linguagem natural sobre uma mesma entrada de texto em uma única requisição para o serviço. Para tanto foram separas em três principais camadas de operação por qual a entrada será sequencialmente processada. Os diagrama de sequência abaixo ilustra o fluxo do processamento:

![](https://i.ibb.co/pjXctqp/Activity-Custom-Pipeline.png)

O Diagrama de estado de máquina abaixo apresenta as representações dos possíveis tipos de dados de acordo com os processamentos selecionados:

![](https://i.ibb.co/SNW1gcs/cusom-pipeline-statemachine.png)