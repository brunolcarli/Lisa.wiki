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