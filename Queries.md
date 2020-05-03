Esta página apresenta exemplos das consultas da API, ilustrando as requisições do tipo `query` que serão disponibilizadas.

## Índice rápido

- [extração de sentimento](https://github.com/brunolcarli/Lisa/wiki/Queries#sentimentextraction)
- [extração de sentimento em lote](https://github.com/brunolcarli/Lisa/wiki/Queries#sentimentBatchExtraction)
- [nível ofensivo do texto](https://github.com/brunolcarli/Lisa/wiki/Queries#textoffenselevel)
- [polaridade das palavras](https://github.com/brunolcarli/Lisa/wiki/Queries#wordpolarity)
- [nível ofensivo das palavras](https://github.com/brunolcarli/Lisa/wiki/Queries#wordoffenselevel)
- [segmentação de sentenças](https://github.com/brunolcarli/Lisa/wiki/Queries#sentencesegmentation)
- [tokenização](https://github.com/brunolcarli/Lisa/wiki/Queries#wordtokenize)
- [remoção de pontuação](https://github.com/brunolcarli/Lisa/wiki/Queries#removepunctuation)
- [lemming](https://github.com/brunolcarli/Lisa/wiki/Queries#lemmatize)
- [stemming](https://github.com/brunolcarli/Lisa/wiki/Queries#stemming)
- [remoção de stop words](https://github.com/brunolcarli/Lisa/wiki/Queries#removestopwords)
- [dependency parsing](https://github.com/brunolcarli/Lisa/wiki/Queries#dependecyparse)
- [etiquetação morfossintática](https://github.com/brunolcarli/Lisa/wiki/Queries#partofspeech)
- [inspeção de tokens](https://github.com/brunolcarli/Lisa/wiki/Queries#inspecttokens)
- [similaridade de termos](https://github.com/brunolcarli/Lisa/wiki/Queries#similarity)
- [custom pipeline](https://github.com/brunolcarli/Lisa/wiki/Queries#custompipeline)


## sentimentExtraction

`sentimentExtraction` realiza a ponderação de uma mensagem polarizando-a em um resultado que varia entre -1 e 1.

**Parâmetros**:
    - `text`: *string* : Texto a ser processado

### Exemplo positivo:

```js
query{
  sentimentExtraction(text: "Adorei o jantar, estava maravilhoso!")
}
```

Resposta da requisição:

```json
{
  "data": {
    "sentimentExtraction": 0.06666666666666667
  }
}
```

### Exemplo Neutro

```js
query{
  sentimentExtraction(text: "Sabia que o sabiá sabia assobiar?")
}
```

Resposta da requisição:

```json
{
  "data": {
    "sentimentExtraction": 0
  }
}
```

### Exemplo Negativo

```js
query {
  sentimentExtraction(text:"Infelizmente gostaria de cancelar a assinatura pois os serviços não atendram às expectativas propostas!")
}
```

Resposta da requisição:

```json
{
  "data": {
    "sentimentExtraction": -0.011111111111111112
  }
}
```

## textOffenseLevel

Esta consulta verifica o nível de ofensividade de uma mensagem, indicando se esta pode possuir conteúdo ofensas e palavrões.

**Parâmetros**:
    - `text` : *string* : Mensagem a ser processada

## Exemplo de mensagem possivelmente ofensiva

```js
query {
  textOffenseLevel(text: "Você está fazendo isso de uma forma burra!"){
    text
    average
    isOffensive
  }
}
```

Resposta da requisição:

```json
  "data": {
    "textOffenseLevel": {
      "text": "Você está fazendo isso de uma forma burra!",
      "average": 0.25,
      "isOffensive": true
    }
  }
}
```

A API sugere que esta mensagem seja ofensiva (`"result": true`) com uma probabilidade de `0.25` ou, **25%**.

### Exemplo de frase não ofensiva

```js
query {
  textOffenseLevel(text: "Concordo, esta parece ser uma boa solução!"){
    text
    average
    isOffensive
  }
}
```

Resposta da requisição:


```json
{
  "data": {
    "textOffenseLevel": {
      "text": "Concordo, esta parece ser uma boa solução!",
      "average": 0,
      "isOffensive": false
    }
  }
}
```

## wordPolarity

A consulta por `wordPolarity` retorna a polaridade do sentimento detectado em cada termo fornecido em uma lista de palavras. A resposta retorna uma lista contendo objetos que descrevem a palavra processada e a polaridade identificada para a mesma.

**Parâmetros**:
- `wordList` : *list*:> *str* : Lista de palavras a serem processadas.

```js
query{
  wordPolarity(wordList: ["Lindo", "Feio", "Horrível", "Sensato", "Negociável"]) {
    token
    polarity
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "wordPolarity": [
      {
        "token": "Lindo",
        "polarity": 1
      },
      {
        "token": "Feio",
        "polarity": -1
      },
      {
        "token": "Horrível",
        "polarity": -1
      },
      {
        "token": "Sensato",
        "polarity": 1
      },
      {
        "token": "Negociável",
        "polarity": 0
      }
    ]
  }
}
```

## wordOffenseLevel

Recebe uma lista de termos e os classifica como ofensivos ou não. A requisição retorna uma lista de objetos contendo a raiz do termo, um inteiro representando se ofensivo (1) ou não (0) e um booleando representando também se ofensivo ou não.


**Parâmetros**

- `wordList` : *List* |> *string* : Lista de termos para serem analisados.


## Exemplo

```js
query{
    wordOffenseLevel(wordList: ["Burro", "Feio", "Belo", "Azedo"]) {
        token
	value
	isOffensive
    }
}
```

Resposta da requisição:

```json
{
  "data": {
    "wordOffenseLevel": [
      {
        "token": "burr",
        "value": 1,
        "isOffensive": true
      },
      {
        "token": "fei",
        "value": 1,
        "isOffensive": true
      },
      {
        "token": "bel",
        "value": 0,
        "isOffensive": false
      },
      {
        "token": "azed",
        "value": 0,
        "isOffensive": false
      }
    ]
  }
}
```



## sentenceSegmentation

Realiza a fragmentação de um texto, separando-o em sentenças. A consulta retorna o texto fornecido, uma lista de sentenças extraídas do texto bruto processado e um campo informando quantas sentenças foram encontradas.

**Parâmetros**:
- `text`: *string* : Mensagem a ser processada!


### Exemplo de consulta

```js
query{
  sentenceSegmentation(text: "Não se deve contar com a minoria silenciosa, pois o silêncio é algo frágil. Um ruído alto... e está tudo acabado. O povo está amedrontado e desorganizado demais. Alguns tiveram a oportunidade de protestar, mas foram como vozes gritando no deserto. O Barulho é Relativo ao Silêncio que o Precede. Quanto Mais Absoluta a Quietude, Mas Devastadoras as Palmas. - V de Vingança") {
    inputedData
    numSentences
    output
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "sentenceSegmentation": {
      "inputedData": "Não se deve contar com a minoria silenciosa, pois o silêncio é algo frágil. Um ruído alto... e está tudo acabado. O povo está amedrontado e desorganizado demais. Alguns tiveram a oportunidade de protestar, mas foram como vozes gritando no deserto. O Barulho é Relativo ao Silêncio que o Precede. Quanto Mais Absoluta a Quietude, Mas Devastadoras as Palmas. - V de Vingança",
      "numSentences": 7,
      "output": [
        "Não se deve contar com a minoria silenciosa, pois o silêncio é algo frágil.",
        "Um ruído alto... e está tudo acabado.",
        "O povo está amedrontado e desorganizado demais.",
        "Alguns tiveram a oportunidade de protestar, mas foram como vozes gritando no deserto.",
        "O Barulho é Relativo ao Silêncio que o Precede.",
        "Quanto Mais Absoluta a Quietude, Mas Devastadoras as Palmas.",
        "- V de Vingança"
      ]
    }
  }
}
```

## wordTokenize

Realiza a atomização da sentença fornecida, retornando um objeto contendo o texto fornecido, a saída contendo a  lista de tokens encontrados na sentença e um campo indicando a quantia de tokens encontrados.

**Parâmetros**:
- `text`: *string* : Mensagem a ser processada!

### Exemplo de requisição

```js
query{
  wordTokenize(text: "O rato roeu a roupa do rei de Roma.") {
    inputedData
    output
    numTokens
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "wordTokenize": {
      "inputedData": "O rato roeu a roupa do rei de Roma.",
      "output": [
        "O",
        "rato",
        "roeu",
        "a",
        "roupa",
        "do",
        "rei",
        "de",
        "Roma",
        "."
      ],
      "numTokens": 10
    }
  }
}
```

## removePunctuation

Remove a pontuação contida no texto fornecido. Retorna uma lista de tokens que não sejam pontuação.

**Parâmetros**:

- `text`: *string* : Texto a ser processado;

### Exemplo de consulta

```js
query{
  removePunctuation(text: "Olá, boa tarde! Eu vim para a entrevista de emprego.")
}
```

Resposta da requisição:

```json
{
  "data": {
    "removePunctuation": [
      "Olá",
      "boa",
      "tarde",
      "Eu",
      "vim",
      "para",
      "a",
      "entrevista",
      "de",
      "emprego"
    ]
  }
}
```


## lemmatize

Extrai o lemma do texto fornecido retornando uma lista dos lemmas extraídos.

**Parâmetros**:

- `text`: *string* : Texto a ser processado;

### Exemplo:

```js
query{
  lemmatize(text: "Fui até o mercado e comprei duas sacoladas de legumes e verduras")
}
```

Resposta da requisição:

```json
{
  "data": {
    "lemmatize": [
      "Fui",
      "até",
      "o",
      "mercar",
      "e",
      "comprar",
      "dois",
      "sacoladas",
      "de",
      "legume",
      "e",
      "verdura"
    ]
  }
}
```

## removeStopWords

Remove as palavras vazias do texto fornecido.

**Parâmetros**:

- `text`: *string* : Texto a ser processado;

### Exemplo

```js
query{
  removeStopWords(text: "o livro é um mestre que fala mas que não responde. - Platão") {
    inputedData
    textOutput
    listOutput
    removedTokensCount
    removedTokens
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "removeStopWords": {
      "inputedData": "o livro é um mestre que fala mas que não responde. - Platão",
      "textOutput": "livro mestre fala responde.- Platão",
      "listOutput": [
        "livro",
        "mestre",
        "fala",
        "responde",
        ".",
        "-",
        "Platão"
      ],
      "removedTokensCount": 7,
      "removedTokens": [
        "o",
        "é",
        "um",
        "que",
        "mas",
        "que",
        "não"
      ]
    }
  }
}
```

## dependecyParse

Realiza o processamento de análise de relações de dependências, retornando uma lista de objetos contendo dados do termo, os nós filhos e nós ancestrais relacionados à este termo, sendo o termo cada palavra contida na mensagem fornecida.

**Parâmetros**:
- `text` : *string* : Mensagem a ser processada.

## Exemplo

```js
query{
  dependencyParse(text: "Aragorn filho de Arathorn herdeiro de Isildur e do trono de Gondor") {
    element
    children
    ancestors
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "dependencyParse": [
      {
        "element": "Aragorn",
        "children": [
          "filho",
          "Arathorn",
          "trono"
        ],
        "ancestors": []
      },
      {
        "element": "filho",
        "children": [],
        "ancestors": [
          "Aragorn"
        ]
      },
      {
        "element": "de",
        "children": [],
        "ancestors": [
          "Arathorn",
          "Aragorn"
        ]
      },
      {
        "element": "Arathorn",
        "children": [
          "de",
          "herdeiro",
          "Isildur"
        ],
        "ancestors": [
          "Aragorn"
        ]
      },
      {
        "element": "herdeiro",
        "children": [],
        "ancestors": [
          "Arathorn",
          "Aragorn"
        ]
      },
      {
        "element": "de",
        "children": [],
        "ancestors": [
          "Isildur",
          "Arathorn",
          "Aragorn"
        ]
      },
      {
        "element": "Isildur",
        "children": [
          "de"
        ],
        "ancestors": [
          "Arathorn",
          "Aragorn"
        ]
      },
      {
        "element": "e",
        "children": [],
        "ancestors": [
          "do",
          "trono",
          "Aragorn"
        ]
      },
      {
        "element": "do",
        "children": [
          "e"
        ],
        "ancestors": [
          "trono",
          "Aragorn"
        ]
      },
      {
        "element": "trono",
        "children": [
          "do",
          "Gondor"
        ],
        "ancestors": [
          "Aragorn"
        ]
      },
      {
        "element": "de",
        "children": [],
        "ancestors": [
          "Gondor",
          "trono",
          "Aragorn"
        ]
      },
      {
        "element": "Gondor",
        "children": [
          "de"
        ],
        "ancestors": [
          "trono",
          "Aragorn"
        ]
      }
    ]
  }
}
```

## stemming

Extraí a raiz dot termo de cada palavra fornecida na lista. Retorna uma lisa de objetos contendo o termo original e a raiz extraída.

**Parâmetros*:
- `wordList` : *list* |> *string : Lista de termos a serem processados;

### Exemplo:

Retorna a raiz do verbo **consulta** no Presente, Pretérito Perfeito e Futuro do presente:

```js
query{
  stemming(wordList: [
    # Presente
    "consulto", "consultas", "consulta", "consultamos", "consultais", "consultam",
    # Pretérito Perfeito
    "consultei", "consultaste", "consultou", "consultamos", "consultastes", "consultaram",
    # Futuro do Presente
    "consultarei", "consultarás", "consultará", "consultaremos", "consultareis", "consultarão"
  ]) {
    token
    root
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "stemming": [
      {
        "token": "consulto",
        "root": "consult"
      },
      {
        "token": "consultas",
        "root": "consult"
      },
      {
        "token": "consulta",
        "root": "consult"
      },
      {
        "token": "consultamos",
        "root": "consult"
      },
      {
        "token": "consultais",
        "root": "consult"
      },
      {
        "token": "consultam",
        "root": "consult"
      },
      {
        "token": "consultei",
        "root": "consult"
      },
      {
        "token": "consultaste",
        "root": "consult"
      },
      {
        "token": "consultou",
        "root": "consult"
      },
      {
        "token": "consultamos",
        "root": "consult"
      },
      {
        "token": "consultastes",
        "root": "consult"
      },
      {
        "token": "consultaram",
        "root": "consult"
      },
      {
        "token": "consultarei",
        "root": "consult"
      },
      {
        "token": "consultarás",
        "root": "consult"
      },
      {
        "token": "consultará",
        "root": "consult"
      },
      {
        "token": "consultaremos",
        "root": "consult"
      },
      {
        "token": "consultareis",
        "root": "consult"
      },
      {
        "token": "consultarão",
        "root": "consult"
      }
    ]
  }
}
```

Perceba que todas as raízes são a mesma, pois é a mesma raiz que origina todas as vertentes do verbo.

## partOfSpeech

Retorna a etiquetação morfossintática do texto fornecido, retornando uma lista de objetos identificando cada termo, sua etiqueta e descrição processados.

- `text`: *string* : Texto a ser processado;

### Exemplo

```js
query{
    partOfSpeech(text: "O rato roeu a roupa do rei de Roma") {
        token
        tag
        description
    }
}
```

Resposta da requisição:

```json
{
  "data": {
    "partOfSpeech": [
      {
        "token": "O",
        "tag": "DET",
        "description": "artigo"
      },
      {
        "token": "rato",
        "tag": "NOUN",
        "description": "substantivo"
      },
      {
        "token": "roeu",
        "tag": "VERB",
        "description": "verbo"
      },
      {
        "token": "a",
        "tag": "DET",
        "description": "artigo"
      },
      {
        "token": "roupa",
        "tag": "NOUN",
        "description": "substantivo"
      },
      {
        "token": "do",
        "tag": "ADP",
        "description": "adposição"
      },
      {
        "token": "rei",
        "tag": "NOUN",
        "description": "substantivo"
      },
      {
        "token": "de",
        "tag": "ADP",
        "description": "adposição"
      },
      {
        "token": "Roma",
        "tag": "PROPN",
        "description": "nome próprio"
      }
    ]
  }
}
```

## inspectTokens

Analisa token por token em uma mensagem retornando uma lista de objetos contendo dados informativos de cada token examinado.

**parâmetros**:

- `text` : *str* : Mensagem a ser examinada.

### Exemplo

```js
query{
  inspectTokens(text: "Peixe no aquário") {
    token
    isAlpha
    isAscii
    isCurrency
    isDigit
    isPunct
    isSpace
    isStop
    lemma
    posTag
    polarity
    isOffensive
    root
    vector
  }
}
```

Resposta da requisição:

```json
{
  "data": {
    "inspectTokens": [
      {
        "token": "Peixe",
        "isAlpha": true,
        "isAscii": true,
        "isCurrency": false,
        "isDigit": false,
        "isPunct": false,
        "isSpace": false,
        "isStop": false,
        "lemma": "Peixe",
        "posTag": "NOUN",
        "polarity": 0,
        "isOffensive": false,
        "root": "peix",
        "vector": [
          9.681486129760742,
          0.7850509881973267,
          6.894711494445801,
          0.00007387995719909668,
          6.821507453918457,
          4.876534461975098,
          -4.660430908203125,
          -4.954383850097656,
          -1.173343300819397,
          1.4070498943328857,
          4.074113368988037,
          -0.028700947761535645,
          -1.8241636753082275,
          1.7743091583251953,
          -1.8750070333480835,
          2.1802988052368164,
          -0.417133092880249,
          0.591529130935669,
          -0.6764757037162781,
          0.846074104309082,
          2.4198970794677734,
          0.3109086751937866,
          2.414344310760498,
          5.640916347503662,
          4.063932418823242,
          -4.803115367889404,
          -5.695318222045898,
          -9.601390838623047,
          -0.2622796893119812,
          -5.846070289611816,
          -0.5666556358337402,
          -3.409106731414795,
          7.40817928314209,
          7.806093215942383,
          -5.275936603546143,
          1.0277414321899414,
          3.7566637992858887,
          -1.2909703254699707,
          -4.000974178314209,
          10.01508903503418,
          -1.1165814399719238,
          2.683013439178467,
          -2.3059098720550537,
          -0.3250763416290283,
          2.9633095264434814,
          -5.905859470367432,
          0.4732208251953125,
          7.327462196350098,
          0.32507121562957764,
          -1.2142059803009033,
          -7.055340766906738,
          -9.121950149536133,
          -6.175444602966309,
          -5.033011436462402,
          -1.3194468021392822,
          7.211511611938477,
          2.1381258964538574,
          -6.187687873840332,
          -4.89420223236084,
          3.628782033920288,
          -6.86893367767334,
          1.1373937129974365,
          7.22604513168335,
          -4.56714391708374,
          0.3798033595085144,
          -0.9439934492111206,
          -0.8512256741523743,
          -3.1305136680603027,
          -2.612262010574341,
          -1.298840880393982,
          4.77878475189209,
          -4.306792259216309,
          -9.248169898986816,
          -1.1775025129318237,
          5.602616786956787,
          2.0801239013671875,
          1.9434902667999268,
          8.563698768615723,
          8.62934684753418,
          -2.6155495643615723,
          -1.0320597887039185,
          10.241268157958984,
          -4.973921775817871,
          5.824146270751953,
          -5.804366111755371,
          6.244480609893799,
          -3.468207597732544,
          4.935530662536621,
          4.811038017272949,
          -1.9436395168304443,
          13.500548362731934,
          -5.350505828857422,
          -8.758637428283691,
          -7.815402030944824,
          0.058711498975753784,
          -5.059357643127441
        ]
      },
      {
        "token": "no",
        "isAlpha": true,
        "isAscii": true,
        "isCurrency": false,
        "isDigit": false,
        "isPunct": false,
        "isSpace": false,
        "isStop": true,
        "lemma": "o",
        "posTag": "PRON",
        "polarity": 0,
        "isOffensive": false,
        "root": "no",
        "vector": [
          3.2867603302001953,
          0.10666906833648682,
          -1.7822824716567993,
          -1.8269903659820557,
          2.291962146759033,
          9.757347106933594,
          -12.227376937866211,
          -3.390449047088623,
          4.227612018585205,
          14.997814178466797,
          2.299798011779785,
          -0.8353847861289978,
          -1.2344374656677246,
          -3.974778652191162,
          -3.133822441101074,
          1.2900012731552124,
          -5.257856369018555,
          -1.7700903415679932,
          -1.4579559564590454,
          -0.5561830997467041,
          4.376496315002441,
          -0.589195966720581,
          1.8146244287490845,
          8.667845726013184,
          3.7717936038970947,
          -9.666418075561523,
          2.7314112186431885,
          -4.899295806884766,
          -5.048417091369629,
          -5.215327739715576,
          0.0031347274780273438,
          -2.605330467224121,
          -1.1378109455108643,
          0.45764219760894775,
          -4.915596961975098,
          2.068392753601074,
          -6.453536510467529,
          -7.622206687927246,
          -0.6321736574172974,
          0.6183967590332031,
          -1.876757264137268,
          -4.008335113525391,
          -0.17512869834899902,
          -1.1286449432373047,
          -0.33781981468200684,
          -5.6688618659973145,
          0.9636009335517883,
          -2.9091193675994873,
          -1.986245036125183,
          4.203254699707031,
          -2.9475746154785156,
          -0.8530247211456299,
          9.497940063476562,
          0.37499669194221497,
          0.7179645299911499,
          0.4677015542984009,
          -12.093208312988281,
          8.66595458984375,
          4.522185802459717,
          8.32934856414795,
          -2.3285021781921387,
          -1.2298346757888794,
          1.3048553466796875,
          1.111525297164917,
          2.868577003479004,
          -0.9644289016723633,
          2.9371838569641113,
          -4.9379963874816895,
          -3.666959524154663,
          6.911696434020996,
          2.4469451904296875,
          -1.4769169092178345,
          0.132493793964386,
          -4.350811958312988,
          -1.1588846445083618,
          -0.1049954891204834,
          -6.116353988647461,
          -3.0479793548583984,
          2.6889431476593018,
          -4.033650875091553,
          7.157031059265137,
          0.9179621934890747,
          -2.1497769355773926,
          4.977758884429932,
          0.42220020294189453,
          11.11931324005127,
          7.930062294006348,
          0.11009019613265991,
          6.9427056312561035,
          4.5667314529418945,
          2.0340821743011475,
          -4.231583595275879,
          0.13125556707382202,
          3.392979145050049,
          -4.402316093444824,
          -2.899061679840088
        ]
      },
      {
        "token": "aquário",
        "isAlpha": true,
        "isAscii": false,
        "isCurrency": false,
        "isDigit": false,
        "isPunct": false,
        "isSpace": false,
        "isStop": false,
        "lemma": "aquário",
        "posTag": "NOUN",
        "polarity": 0,
        "isOffensive": false,
        "root": "aquári",
        "vector": [
          4.04787015914917,
          0.12078806757926941,
          2.0138235092163086,
          -4.991239547729492,
          4.3437981605529785,
          6.603829383850098,
          2.0957140922546387,
          -10.193109512329102,
          2.0073728561401367,
          3.4422478675842285,
          7.862114429473877,
          2.6825449466705322,
          4.3559393882751465,
          -0.396365761756897,
          -0.9197853803634644,
          0.39373528957366943,
          -9.665496826171875,
          13.310312271118164,
          -5.882291793823242,
          4.730596542358398,
          6.7973222732543945,
          0.116951584815979,
          4.886855602264404,
          -1.6597827672958374,
          1.9617843627929688,
          1.8512228727340698,
          2.782576322555542,
          -3.248650550842285,
          -7.701822757720947,
          -0.3786509037017822,
          -2.1120734214782715,
          -1.2638485431671143,
          -2.1596968173980713,
          4.9895219802856445,
          0.18720513582229614,
          -5.603194713592529,
          -5.301227569580078,
          -0.8758389949798584,
          -2.0104520320892334,
          -2.7920358180999756,
          -4.645967960357666,
          -8.028609275817871,
          12.4105224609375,
          -1.1383103132247925,
          0.519715428352356,
          -1.945307970046997,
          -7.289748191833496,
          5.867908477783203,
          -0.271229088306427,
          -4.387167453765869,
          -8.257376670837402,
          0.9186608195304871,
          -9.004308700561523,
          -5.220026016235352,
          -1.502685785293579,
          -5.296399116516113,
          -4.610283851623535,
          6.364203929901123,
          5.182430267333984,
          1.5256646871566772,
          -0.7329014539718628,
          -4.5657501220703125,
          6.022716045379639,
          -2.4128260612487793,
          4.6947550773620605,
          -0.7935419678688049,
          4.759115219116211,
          -1.358829379081726,
          1.1743793487548828,
          1.5006299018859863,
          1.9407011270523071,
          -5.9830217361450195,
          10.36479663848877,
          1.9601409435272217,
          -4.71466064453125,
          -1.5114872455596924,
          -1.8040982484817505,
          2.8449923992156982,
          -6.60400915145874,
          4.201823711395264,
          -1.657488465309143,
          1.747753620147705,
          0.8953002691268921,
          4.383888244628906,
          -2.964691638946533,
          2.401561975479126,
          -3.0214357376098633,
          8.993767738342285,
          -4.782565593719482,
          4.059480667114258,
          5.391252517700195,
          -2.41696834564209,
          -5.9899678230285645,
          -2.280247926712036,
          5.128684997558594,
          0.40266430377960205
        ]
      }
    ]
  }
}
```

## similarity

Compara a similaridade entre dois tokens, retornando um valor entre 0 e 1 indicando a similaridade entre os tokens, sendo 1 o equivalente à igualdade equivalente dos termos.

**Parâmetros**:

- `first` : *string* : Primeiro token.
- `second`: *string* : Segundo token a ser comparado ao primeiro.

### Exemplo de termos pouco similares:

```js
query{
    similarity(first: "Biscoito" second: "Bolacha")
}
```

Resposta da requisição:

```json
{
  "data": {
    "similarity": 0.7715245852104398
  }
}
```

### Exemplo de termos muito similares

```js
query{
    similarity(first: "pássaro" second: "pássaro")
}
```

Resposta da requisição:

```json
{
  "data": {
    "similarity": 1
  }
}
```


## customPipeline

O `customPipeline` permite a consulta de uma série de operações descritas acima sobre uma mesma entrada de texto. As operações podem ser escolhidas nos filtros da query em diferentes combinações. A requisicão permite que se escolha uma lista de operações de pré-processamento, um redutor de termos (stemmer ou lemmer) e um extrator de informações. A requisição também permite que sejam inspecionados os tokens, a custo de um maior tempo de processamento.

**Filtros**:

- `text` : *string* : **Obrigatório** : Texto a ser processado
- `preProces` : *list* : Lista de tarefas de pré-processamento.
- `reducer` : *enum* : Redutor de termo.
- `dataExtraction` : *enum* : Extrator de dados.
- `enableTokenInspection`: *boolean* : Permite a inspeção dos tokens: **Default=false**

### Exemplo de requisição

Neste exemplo solicitamos um pipeline que executa a remoção de stop words, remoção de pontuação e retorna se é um texto ofensivo: 

```js
query{
  customPipeline(
    text: "Quero mais é que você vá se danar!"
    preProcess: [REMOVE_STOPWORDS, REMOVE_PUNCTUATION]
    dataExtraction:TEXT_OFFENSE
  ){
    text
    chosenPreProcessment
    chosenReducer
    chosenDataExtraction
    output
    tokenInspection {
      token
      isAlpha
      isAscii
      isCurrency
      isDigit
      isPunct
      isSpace
      isStop
      lemma
      posTag
      polarity
      isOffensive
      root
    }
  }
}
```

Resposta da Requisição:

```json
{
  "data": {
    "customPipeline": {
      "text": "Quero mais é que você vá se danar!",
      "chosenPreProcessment": [
        "REMOVE_STOPWORDS",
        "REMOVE_PUNCTUATION"
      ],
      "chosenReducer": null,
      "chosenDataExtraction": "TEXT_OFFENSE",
      "output": {
        "is_offensive": true,
        "average": 0.3333333333333333
      },
      "tokenInspection": []
    }
  }
}
```

O pipeline customizado pode ser montado da maneira que a lhe for necessário.


## sentimentBatchExtraction

Esta consulta permite a extração de sentimento sobre uma lista de textos fornecida como entrada. No exemplo abaixo é analisado os dez últimos twits com a tag #bolsonaro no twitter, no dia 3 de Maio de 2020 às 13:59.

Requisição:

```js
query{
  sentimentBatchExtraction(
    textList: [
      "Bolsonaro já teve covid. Foi isso o que o Eduardo disse à Fox (ele não mentiria para o Fox). Sendo assim, ele não tem mais medo de se infectar. E é sobre isso o que se trata, se ele não está em risco \"e daí?\". A ida dele ao povo é sobre ele e seu ego, nada tem a ver com o povo.",
      "Eu tinha dúvida... Acabei com ela... Bolsonaro será reeleito no PRIMEIRO TURNO EM 2022!!",
      "Se o bom senso não parar vocês, o  covid 19 vai.",
      "BOLSONARO JUNTO AO POVO HOJE EM MANIFESTAÇÃO EM SEU APOIO E RESPOSTA AO ... https://youtu.be/eTzHsPp1D8w via @YouTube",
      "Lindo ver o Povo ao lado do Bolsonaro!",
      "Chata é vc com essa porra de fechado com Bolsonaro vai tomar no cu",
      "Sólitos todos @jairbolsonaro é só convocar Capitão .",
      "O irresponsável deve ser denúncia a defensoria do menor e do adolescente por expor a fraquejada que é menor.",
      "Quero ver afastar, vcs não sabem onde estão mexendo! Novamente, quero ver derrubar o Bolsonaro!!!!!!! Nunca serão, a turma do quanto pior melhor. O povo vai pra rua, guerra civil a vista! Oi deixam o PR governar ou sentirão a ira do povo. Recado está dado.",
      "Nosso capitão é honesto! O impossível aconteceu, o que a gente mais se perguntava: será que não existe político honesto? A resposta é BOLSONARO"
    ]
  ){
    count
    positiveOccurrencesCount
    neutralOccurrencesCount
    negativeOccurrencesCount
    positivePercentage
    neutralPercentage
    negativePercentage
    totalSentiment
    positiveSentiments{
      text
      sentiment
    }
    neutralSentiments{
      text
      sentiment
    }
    negativeSentiments{
      text
      sentiment
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "sentimentBatchExtraction": {
      "count": 10,
      "positiveOccurrencesCount": 3,
      "neutralOccurrencesCount": 4,
      "negativeOccurrencesCount": 3,
      "positivePercentage": 0.3,
      "neutralPercentage": 0.4,
      "negativePercentage": 0.3,
      "totalSentiment": -0.27348484848484844,
      "positiveSentiments": [
        {
          "text": "Lindo ver o Povo ao lado do Bolsonaro!",
          "sentiment": 0.2
        },
        {
          "text": "Quero ver afastar, vcs não sabem onde estão mexendo! Novamente, quero ver derrubar o Bolsonaro!!!!!!! Nunca serão, a turma do quanto pior melhor. O povo vai pra rua, guerra civil a vista! Oi deixam o PR governar ou sentirão a ira do povo. Recado está dado.",
          "sentiment": 0.06060606060606061
        },
        {
          "text": "Nosso capitão é honesto! O impossível aconteceu, o que a gente mais se perguntava: será que não existe político honesto? A resposta é BOLSONARO",
          "sentiment": 0.09090909090909093
        }
      ],
      "neutralSentiments": [
        {
          "text": "Eu tinha dúvida... Acabei com ela... Bolsonaro será reeleito no PRIMEIRO TURNO EM 2022!!",
          "sentiment": 0.0
        },
        {
          "text": "BOLSONARO JUNTO AO POVO HOJE EM MANIFESTAÇÃO EM SEU APOIO E RESPOSTA AO ... https://youtu.be/eTzHsPp1D8w via @YouTube",
          "sentiment": 0.0
        },
        {
          "text": "Sólitos todos @jairbolsonaro é só convocar Capitão .",
          "sentiment": 0.0
        },
        {
          "text": "O irresponsável deve ser denúncia a defensoria do menor e do adolescente por expor a fraquejada que é menor.",
          "sentiment": 0.0
        }
      ],
      "negativeSentiments": [
        {
          "text": "Bolsonaro já teve covid. Foi isso o que o Eduardo disse à Fox (ele não mentiria para o Fox). Sendo assim, ele não tem mais medo de se infectar. E é sobre isso o que se trata, se ele não está em risco \"e daí?\". A ida dele ao povo é sobre ele e seu ego, nada tem a ver com o povo.",
          "sentiment": -0.08333333333333333
        },
        {
          "text": "Se o bom senso não parar vocês, o  covid 19 vai.",
          "sentiment": -0.16666666666666666
        },
        {
          "text": "Chata é vc com essa porra de fechado com Bolsonaro vai tomar no cu",
          "sentiment": -0.375
        }
      ]
    }
  }
}
```