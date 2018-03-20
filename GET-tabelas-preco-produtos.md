### URLs

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

* **idProduto:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
* **preco:** preço do produto na tabela de preços (decimal)
* **ativo:** indica se o preço do produto está ativo (boolean)
* **dataAlteracao:** última data de alteração da tabela de preço, no formato dd-mm-aaaa hh:mi:ss (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/425/produtos

```javascript
[
   {
      "idProduto":119,
      "preco":26.5,
      "ativo":true,
      "dataAlteracao":"09-10-2013 19:13:16"
   },
   {
      "idProduto":118,
      "preco":79.2,
      "ativo":false,
      "dataAlteracao":"09-10-2013 19:13:16"
   }
]
```


> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/237/produtos?alteradoApos=01/01/2013 12:00:00

```javascript
[
   {
      "idProduto":19,
      "preco":926.5,
      "ativo":true,
      "dataAlteracao":"09-10-2013 19:13:16"
   }
]
```