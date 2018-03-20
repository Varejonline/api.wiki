### URL

> PUT https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/servicos/:id_servico

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idServico:** id do serviço (long)
* **preco:** preço do serviço na tabela de preços (decimal)

### Retorno

Sucesso:
* HTTP STATUS 200 – OK
* Body: id do serviço que foi definido o preço

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/servicos

'Content-Type'='application/json'

```javascript
   {
      "idServico":23,
      "preco":780.0
   }
```