### URLs

GET https://www.vpsa.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos

GET https://www.vpsa.com.br/apps/api/tabelas-preco/:id_tabela_preco/produtos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **idProduto:** id do produto (long)
* **preco:** preço do produto na tabela de preços (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/tabelas-preco/425/produtos

<pre>
[
   {
      "idProduto":119,
      "preco":26.5
   },
   {
      "idProduto":118,
      "preco":79.2
   }
]
</pre>