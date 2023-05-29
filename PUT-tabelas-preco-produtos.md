### URL

> PUT https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos/:id_produto

Onde: 
* id_tabela_preco é o id da tabela de preço que está sendo atualizada
* id_produto é o id do produto que está sendo atualizado

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idProduto:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
* **preco:** preço do produto na tabela de preços (decimal)

### Retorno

Sucesso:
* HTTP STATUS 200 – OK
* Body: id do produto que foi definido o preço

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos

'Content-Type'='application/json'

```javascript
   {
      "idProduto":119,
      "preco":26.5
   }
```