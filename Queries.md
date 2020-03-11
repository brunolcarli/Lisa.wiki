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

```json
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