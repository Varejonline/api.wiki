### URLs

GET https://integrador.varejonline.com.br/apps/api/devolucoes

GET https://integrador.varejonline.com.br/apps/api/devolucoes/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)
* **produto:** id do produto devolvido (long)

### Retorno

* **id:** id da devolução (long) 
`Obs: São duas sequências de id (uma para devoluções ONLINE e outra para devoluções OFFLINE - vide atributo tipoDevolucao)`
* **data:** data de realização da devolução (string dd-mm-aaaa hh:mm:ss)
* **idEntidade:** id da entidade à qual a devolução pertence (long)
* **idTerceiro:** id do terceiro que realizou a devolução (long)
* **idPedidoOrigem:** id do pedido de venda do item que foi devolvido (long) **(DEPRECATED)**
* **idEntradaGerada:** id da entrada gerada pela devolução (long)
* **tipoDevolucao:** Define se a devolução foi ONLINE (realizada no ERP) ou OFFLINE (realizada no PDV)
* **itensDevolvidos:** lista de itens devolvidos, cada um contendo:
	* **idProduto:** id do produto devolvido (long)
	* **quantidade:** quantidade devolvida do produto (decimal)
	* **valor:** valor devolvido do produto (decimal)
	* **idPedidoOrigem:** id do pedido de venda do item que foi devolvido (long)
	* **idSaidaMercadoria:** id do item vendido (Id do item na [saida](/Varejonline/api/wiki/GET saidas))

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/devolucoes

<pre>
[ 
   { 
      "id":1, 
      "data":"14-05-2013 23:59:59", 
      "idEntidade":10, 
      "idTerceiro":1, 
      "idPedidoOrigem":1813, 
      "idEntradaGerada":114, 
      "tipoDevolucao": "ONLINE",
      "itensDevolvidos":[ 
         { 
            "valor":85, 
            "quantidade":1, 
            "idProduto":55572,
            "idSaidaMercadoria": 678,
            "idPedidoOrigem":1813 
         } 
      ] 
   }, 
   { 
      "id":2, 
      "data":"14-05-2013 23:59:59", 
      "idEntidade":8, 
      "idTerceiro":1, 
      "idPedidoOrigem":464, 
      "idEntradaGerada":128, 
      "tipoDevolucao": "OFFLINE",
      "itensDevolvidos":[ 
         { 
            "valor":99, 
            "quantidade":1, 
            "idProduto":61571,
            "idSaidaMercadoria": 679,
            "idPedidoOrigem":464 
         } 
      ] 
   } 
]
</pre>