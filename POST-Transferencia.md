### URLs

> POST https://integrador.varejonline.com.br/apps/api/transferencia

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **...:** ...
* **...:** ...:
    * **...:** ...

### Retorno

Retorna o ....

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/transferencia

```javascript
   {
      "...": "...",
      "....":[{ .... }, { ....} ]
   }

```

### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 200 – OK
* Body:
```javascript
001243/2019
```

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
```javascript
{
      "idRecurso": 0,
      "codigoMensagem": 10,
      "mensagem": "Descrição do erro"
}
```