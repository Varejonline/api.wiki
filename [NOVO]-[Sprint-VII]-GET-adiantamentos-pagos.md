### URLs

GET https://www.vpsa.com.br/apps/api/adiantamentos-pagos

GET https://www.vpsa.com.br/apps/api/adiantamentos-pagos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da categoria de produto (long)
* **nome:** nome da categoria de produto (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/adiantamentos-pagos

<pre>
[
   {
      "id":10,
      "idEntidade":2,
      "idTerceiro":12,
      "disponivel":true,
      "valorTotal":947.5,
      "valorDisponivel":510
   },
   {
      "id":12,
      "idEntidade":1,
      "idTerceiro":12,
      "disponivel":false,
      "valorTotal":437.5,
      "valorDisponivel":0
   }
]
</pre>
