<table align="center"><tr><td align="center" width="9999">
<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSosIvYWTpBpJ4FGuCCkFqOeia2Nv2YGqXqzsXAOpns5OKZFUSX" align="center" width="280" alt="Project icon">

# Descrição e fundamentação

</td></tr></table>

<hr />

* [Página Inicial](https://github.com/brunolcarli/Lisa/wiki)
* [Breve Fundamentação](#Breve-Fundamentação)
    - [O Processamento de Linguagem Natural](#O-Processamento-de-Linguagem-Natural)
        + [Sentence Segmentation](#Sentence-Segmentation)
        + [Word Tokenization](#Word-Tokenization)
        + [Part of speech](#Part-of-speech)
        + [Text Lemmatization](#Text-Lemmatization)
        + [Stop Words](#Stop-Words)
        + [Dependency Parsing](#Dependency-Parsing)
        + [Named Entity Recognition](#Named-Entity-Recognition)
        + [Coreference Resolution](#Coreference-Resolution)
    - [A Análise de Sentimento](#A-Análise-de-Sentimento)
        + [Análise Afetiva](#Análise-Afetiva)
        + [Análise de Sentimentos](#Análise-de-Sentimentos)
* [Referências](https://github.com/brunolcarli/Lisa/wiki/Refer%C3%AAncias)


<hr />


# Breve Fundamentação

Desde Turing (1950) tentamos otimizar algoritmos para fazer com que máquinas cheguem cada vez mais próximas do comportamento humano, tarefas como reconhecimento de sons, imagens e texto são a realidade em que nos encontramos hoje depois de todos os anos de desenvolvimento da Inteligência Artificial. O desafio legado por Turing permanece como forma de medir o nível de inteligência dos programas de computador que são construídos mesmo nos tempos atuais, e que diariamente são otimizados com novos e novos algoritmos por novos programadores.

> Com o tempo, os cientistas da computação constroem sob o trabalho uns dos outros e inventam algoritmos para coisas novas. Algoritmos combinam-se com outros algoritmos para usar os resultados de outros algoritmos, produzindo resultados para ainda mais algoritmos. (DOMINGOS, 2015; p. 5)

Assim, este projeto pretende disponibilizar algoritmos que possam ser utilizados por cientistas, pesquisadores acadêmicos e demais entusiastas interessados no desenvolvimento de soluções em análise textual.

## O Processamento de Linguagem Natural

Conforme Geitgey (2018), Processamento de Linguagem Natural é um sub-campo da Inteligência Artificial cujo foco está em permitir que computadores entendam e processem a linguagem humana, Gariba et al. (2005) apud Neto, Tonin e Prietch (2010) comenta que o PLN facilita a interação do usuário com o software, simplificando a comunicação e passagem de conhecimento. Neto, Tonin e Prietch (2010) ainda afirmam que os estudos acerca do tratamento informatizado da língua natural iniciaram-se na década de 50, demonstrando que a pesquisa nesta área está sendo realizada em um período de tempo considerável.

De acordo com Macedo (2018) há dois componentes principais em PLN, sendo eles o NLU (Natural Language Understanding.  Em português: Entendimento de Linguagem Natural) e o NLG (Natural Language Generation. Em português: Geração de Linguagem Natural), sendo o primeiro, de acordo com o autor Op. cit.  o primeiro componente do PLN, caracterizando-se pelo processo de converter a linguagem natural para uma representação útil através de ferramentas linguísticas. E o segundo sendo o processo de gerar linguagem natural através após o processamento da informação, dado o output gerado pelo processamento a máquina será capaz de gerar linguagem natural. Para o escopo deste projeto será focado somente no desenvolvimento de ferramentas, métodos e técnicas voltados para o primeiro componente (NLU), tendo em vista que o objetivo da API será fornecer processamento para uma entrada de texto, onde a geração de linguagem ficará a cargo do cliente que consumirá a API dado o output gerado pela plataforma.
As ferramentas, métodos e técnicas de PLN a serem implementados são citadas por Geitgey (2018), sendo brevemente descritas a seguir:

### Sentence Segmentation

A segmentação de sentenças, é descrita pelo autor Op. cit. como o ato de fragmentar o texto separando-o em sentenças, Walker et al. (2001) comentam que esta parte do processamento é uma das primeiras etapas importantes para qualquer sistema de PLN.

### Word Tokenization

O Word Tokenization (Tokenização de Palavras), também chamado de atomização (CARVALHO; SIMÕES, 2018), é o processo de fragmentar as sentenças em palavras isoladas (tokens), o que inclui ainda, segundo Geitgey (2018), as pontuações no texto, considerando-os da mesma forma como tokens, pois os mesmos também possuem significado. Para Trim (2013), “Naturalmente, antes que qualquer processamento de texto real seja feito, o texto precisa ser segmentado em unidades linguísticas como palavras, pontuação, números, alfanuméricos, etc. Esse processo é chamado de tokenização.” comentando também que a Tokenização é uma espécie de pré-processamento em um certo sentido, dado que esta etapa é baseada na identificação das unidades básicas a serem processadas.

### Part of speech

Esta etapa, de acordo com Geitgey (2018), também chamado de Etiquetação Morfossintática (CARVALHO; SIMÕES, 2018), é o processo de classificar a classe gramatical das unidades básicas (tokens). Isto é, identificar se dada unidade corresponde à um substantivo, um verbo, um adjetivo, etc. Geitgey (2018) comenta que saber esta informação é essencial para identificar o significado do contexto presente na sentença. O autor ainda salienta a importância de compreender que, a máquina na verdade não “entende” realmente o que cada palavra significa da mesma forma que os humanos entendem, mas que esta é uma técnica completamente baseada em estatística, baseando-se em similaridades presentes em sentenças e palavras anteriormente classificadas.

### Text Lemmatization

De acordo com o autor Op. cit. o processo de Lemmatization (Lematização) consiste em identificar a forma mais básica de cada palavra contida na sentença, esta forma básica é chamada lemma.

> A lematização sintetiza, dentro de si, um reconhecimento da variação morfológica da unidade reconhecida como tal e também das suas combinatórias sintáticas. Essas combinatórias tendem a ser explicitadas no espaço do verbete destinado a exemplos, abonações e também no segmento tradicionalmente reservado às locuções em que a palavra lematizada participe, usualmente apresentadas como subverbetes de um verbete principal. (BEVILACQUA; FINATTO, 2006)

O processo de Lematização facilita a classificação por similaridade de unidades básicas para compreensão do contexto. De acordo com  Geitgey (2018) esta tarefa é comumente realizada através de tabelas de consultas das formas de palavras do lema baseando-se em sua classe gramatical.

### Stop Words

Os Stop Words (Palavras Vazias), de acordo com Macedo (2018), “são palavras comuns que normalmente não contribuem para o significado de uma frase”, dentre estas pode-se citar “o”, “a”, “um”, “em”, dentre outras muitas unidades básicas. De acordo com Geitgey (2018), ao aplicar estatística em textos, estas palavras são responsáveis por causar muito ruído (noise) na informação, pois as mesmas frequentemente aparecem com mais facilidade podendo comprometer a qualidade da análise.

### Dependency Parsing

Esta etapa, segundo Geitgey (2018) consiste em identificar como as palavras contida na sentença relacionam-se entre si. Estabelecendo como objetivo a elaboração de uma árvore (grafo) que atribui uma unidade básica principal, ou raiz, para cada outra palavra existente na sentença, sendo esta unidade raiz o verbo principal da sentença.

> Abordagens baseadas em dependência para análise sintática assumem que a estrutura sintática de uma sentença pode ser analisada em termos de relações de dependência binária entre as unidades léxicas, unidades que no caso mais simples são tomadas para corresponder diretamente aos tokens da sentença. É muito natural representar essa estrutura por um grafo direcionado, com vértices representando tokens de entrada e arestas representando relações de dependência. (BALLESTEROS; NIVRE, 2012)

Esta etapa apresenta uma tarefa de alta complexidade dado que muitas palavras podem ser ambíguas e ocasionalmente gerar erros dependendo do contexto em que estão inseridas, necessitando uma implementação delicada dos algoritmos ou ainda, a utilização de algoritmos já existentes para execução do processamento desta etapa.

### Named Entity Recognition

De acordo com Geitgey (2018), o objetivo desta etapa consiste em identificar e classificar os substantivos que identificam conceitos presentes no mundo real. O autor cita alguns elementos que estes sistemas comumente classificam:

- Nomes de pessoas;
- Nomes de empresas;
- Localizações Geográficas;
- Nomes de Produtos;
- Datas e horas;
- Quantidades monetárias;
- Nomes de eventos;

Para Derczynski et al. (2015) esta tarefa representa uma das principais tarefas de extração de informações.  Banerjee (2018) define Named Entity Recognition como:

> extração de entidade classifica as entidades nomeadas que estão presentes em um texto em categorias predefinidas como “indivíduos”, “empresas”, “lugares”, “organização”, “cidades”, “datas”, “terminologias de produtos” etc. riqueza de conhecimento semântico para o seu conteúdo e ajuda você a entender prontamente o assunto de qualquer texto. (BANERJEE, 2018)

O autor Op. cit. ainda destaca alguns exemplos de caso de uso desta tarefa, como a classificação de conteúdo para algoritmos de busca eficiente e suporte ao usuário.


### Coreference Resolution
Coreference Resolution (Resolução de Correferência) é a última tarefa mencionada por Geitgey (2018), também citada pelo mesmo como uma das mais difíceis etapas de ser implementada no PLN. Salientando que apesar dos avanços na evolução dos algoritmos de Deep Learning, as técnicas utilizadas para esta tarefa são mais precisas, porém não tão perfeitas. Ela consiste em mapear pronomes a seus objetos através das sentenças. 

> Resolução de núcleo de frase nominal (ou simplesmente resolução de correferência) é o problema de identificar todas as frases nominais (NPs) que se referem à mesma entidade em um texto. O problema da resolução de correferência é fundamental no campo do processamento de linguagem natural (PLN) devido à sua utilidade para outras tarefas de PLN[...]. (STOYANOV et al., 2010)

Um exemplo que ilustra esta tarefa pode ser descrito através da seguinte frase: “Joãozinho é um garoto levado, ele não respeita os mais velhos”, o objetivo do algoritmo é identificar que “ele” refere-se à “Joãozinho”.

## A Análise de Sentimento

Atualmente, como descreve Rosa (2015), a web tem sido um ambiente onde as pessoas têm expressado sentimentos através de texto compartilhado por meio de inúmeras aplicações de redes sociais. É neste ponto que as empresas despertam o interesse pela análise de sentimentos e mineração de opiniões, pois 

> Se uma pessoa, por exemplo, tem uma boa experiência com um produto e compartilha essa opinião publicamente em uma rede social, outras pessoas terão acesso a esse comentário e poderão concordar ou não com essa opinião. Quando a maioria dos comentários sobre um produto é positiva, pode-se inferir que este produto tem uma boa aceitação das pessoas. (ROSA, 2015)

De acordo com Rosa (2015) ainda, comentários que sejam positivos refletem aceitação e aprovação a respeito de um determinado elemento. Por outro lado, da mesma forma, comentários negativos refletem a reprovação ou desconformidade com o assunto em particular.
Uma observação interessante deixada por Rosa (2015) é a diferenciação entre análise afetiva e análise de sentimentos. A primeira preocupa-se com a identificação de emoções nas sentenças, como raiva, tristeza, alegria, entre outras. Por sua vez a análise de sentimentos busca classificar um texto como positivos, negativos ou neutros.

### Análise Afetiva

Para Cambria, Livingstone e Hussain (2012) as emoções são “complexos estados de sentimentos que resultam e em reações físicas e psicológicas, influenciando tanto o pensamento como o comportamento” complementando que o estudo das emoções ainda é um dos mais confusos capítulos abertos da psicologia.
Cambria, Livingstone e Hussain (2012) afirmam haver mais de 90 definições de emoções através dos últimos séculos, incluindo uma infinidade de teorias e descrições para as mesmas.

> As emoções influenciam a cognição e, portanto, a inteligência, especialmente quando envolve tomada de decisão social e interação. Por essa razão, as emoções humanas e sua modelagem é cada vez mais entendida como um aspecto crucial no desenvolvimento de sistemas inteligentes.  (CAMBRIA; LIVINGSTONE; HUSSAIN, 2012)

Em dados apresentados por Cambria, Livingstone e Hussain (2012) são demonstrados 22 diferentes tipos de emoções básicas, além de um mapeamento cartesiano bidimensional para as emoções propostas e seus respectivos valores de ativação, sendo este o modelo proposto por Whissell (1989) apud Cambria, Livingstone e Hussain (2012). Posteriormente apresenta o modelo de ampulheta apresentando melhores resultados na classificação de emoções, legando-nos que:

> No futuro, estaremos explorando o modelo para o desenvolvimento de sistemas de sensibilidade emocional em diferentes campos, a fim de explorar o quanto o modelo é generalizável e adequado para potencialmente qualquer aplicação de computação afetiva. CAMBRIA; LIVINGSTONE; HUSSAIN, 2012)


### Análise de Sentimentos

Como especificado por Farhadloo e Rolland (2016), a Análise de Sentimentos (ou Mineração de Opiniões), une diferentes áreas do conhecimento, tal como o processamento de linguagem, mineração de dados e texto. Na Análise de Sentimentos:

> o objetivo é descobrir a opinião expressa por pessoas através da linguagem escrita (texto). Sentimento nesse contexto significa “o sentimento de alguém por algo”, “experiência pessoal”, “um sentimento em particular’, “uma atitude perante algo” ou “uma opinião” (FARHADLOO; ROLLAND, 2016)

Rosa (2015) corrobora com estas premissas através da definição de “sentimento” pelo dicionário Michaelis, onde tal termo “expressa uma opinião e significa a faculdade intuitiva que alguém possui de perceber ou apreciar as qualidades ou méritos de algo”, podendo, ainda segundo a autora “expressar o grau de satisfação ou insatisfação de um usuário perante um produto, serviço ou evento” que pode ser medido através de um grau de intensidade que pode variar de negativo para positivo (ROSA, 2015).
	A análise léxica se mostra neste contexto como método inerente à classificação de polaridades de sentenças em Análise de Sentimentos, Rosa (2015) afirma que “Analisar tanto o significado individual de uma palavra como o significado da palavra em um determinado contexto é fundamental para uma boa análise de sentimentos e polaridade”. Firmando aqui uma inexorável conexão com os procedimentos de PLN quando discorre que “a análise léxica estuda as unidades do vocabulário, ou seja, as palavras portadoras de sentido: substantivos, adjetivos, verbos, advérbios, entre outras.”.
	De acordo com Taboada et al. (2010) os algoritmos baseados em método léxico se mostram muito robustos e facilmente adaptáveis por múltiplas fontes de conhecimento, desenvolvendo bons resultados e performance em diferentes domínios, apresentando-se como uma opção ótima para este projeto.
