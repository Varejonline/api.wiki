### URLs

GET https://www.vpsa.com.br/apps/api/tabelas-preco/:id_tabela_preco/servicos

GET https://www.vpsa.com.br/apps/api/tabelas-preco/:id_tabela_preco/servicos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **idProduto:** id do serviço (long)
* **preco:** preço do serviço na tabela de preços (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/tabelas-preco/425/produtos

<pre>
[
   {
      "idServico":23,
      "preco":780.0
   },
   {
      "idServico":74,
      "preco":65.0
   }
]
</pre>