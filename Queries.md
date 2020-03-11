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

