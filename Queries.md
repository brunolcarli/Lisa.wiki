Esta página apresenta exemplos das consultas da API, ilustrando as requisições do tipo `query` que serão disponibilizadas.

## textClassifier

`textClassifier` realiza a ponderação de uma mensagem polarizando-a em um resultado que varia entre -1 e 1.

**Parâmetros**:
    - `text`: *string* : Texto a ser processado

### Exemplo positivo:

```js
query{
  textClassifier(text: "Adorei o jantar, estava maravilhoso!")
}
```

Resposta da requisição:

```json
{
  "data": {
    "textClassifier": 0.06666666666666667
  }
}
```

### Exemplo Neutro

```js
query{
  textClassifier(text: "Sabia que o sabiá sabia assobiar?")
}
```

Resposta da requisição:

```json
{
  "data": {
    "textClassifier": 0
  }
}
```

### Exemplo Negativo

```js
query {
  textClassifier(text:"Infelizmente gostaria de cancelar a assinatura pois os serviços não atendram às expectativas propostas!")
}
```

Resposta da requisição:

```json
{
  "data": {
    "textClassifier": -0.011111111111111112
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
    result
  }
}
```

Resposta da requisição:

```json
  "data": {
    "textOffenseLevel": {
      "text": "Você está fazendo isso de uma forma burra!",
      "average": 0.25,
      "result": true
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
    result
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
      "result": false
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
    word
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
        "word": "Lindo",
        "polarity": 1
      },
      {
        "word": "Feio",
        "polarity": -1
      },
      {
        "word": "Horrível",
        "polarity": -1
      },
      {
        "word": "Sensato",
        "polarity": 1
      },
      {
        "word": "Negociável",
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
        root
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
        "root": "burr",
        "value": 1,
        "isOffensive": true
      },
      {
        "root": "fei",
        "value": 1,
        "isOffensive": true
      },
      {
        "root": "bel",
        "value": 0,
        "isOffensive": false
      },
      {
        "root": "azed",
        "value": 0,
        "isOffensive": false
      }
    ]
  }
}
```



## sentenceSegmentation

Realiza a fragmentação de um texto, separando-o em sentenças.

**Parâmetros**:
- `text`: *string* : Mensagem a ser processada!


### Exemplo de consulta

```js
query{
  sentenceSegmentation(text: "Não se deve contar com a minoria silenciosa, pois o silêncio é algo frágil. Um ruído alto... e está tudo acabado. O povo está amedrontado e desorganizado demais. Alguns tiveram a oportunidade de protestar, mas foram como vozes gritando no deserto. O Barulho é Relativo ao Silêncio que o Precede. Quanto Mais Absoluta a Quietude, Mas Devastadoras as Palmas. - V de Vingança")
}
```

Resposta da requisição:

```json
{
  "data": {
    "sentenceSegmentation": [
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
  removeStopWords(text: "o livro é um mestre que fala mas que não responde. - Platão")
}
```

Resposta da requisição:

```json
{
  "data": {
    "removeStopWords": [
      "livro",
      "mestre",
      "fala",
      "responde",
      ".",
      "-",
      "Platão"
    ]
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

##partOfSpeech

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