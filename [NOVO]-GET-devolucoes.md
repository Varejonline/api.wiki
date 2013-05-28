### URLs

GET https://www.vpsa.com.br/apps/api/devolucoes

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **data:** 
* **idProduto:** 

### Retorno

### Exemplo

GET https://www.vpsa.com.br/apps/api/devolucoes

<pre>
[ 
   { 
      "id":1, 
      "data":"14-05-2013", 
      "idEntidade":10, 
      "idTerceiro":1, 
      "idPedidoOrigem":1813, 
      "idEntradaGerada":114, 
      "itensDevolvidos":[ 
         { 
            "valor":85, 
            "quantidade":1, 
            "idProduto":55572 
         } 
      ] 
   }, 
   { 
      "id":2, 
      "data":"15-05-2013", 
      "idEntidade":8, 
      "idTerceiro":1, 
      "idPedidoOrigem":464, 
      "idEntradaGerada":128, 
      "itensDevolvidos":[ 
         { 
            "valor":99, 
            "quantidade":1, 
            "idProduto":61571 
         } 
      ] 
   } 
]
</pre>