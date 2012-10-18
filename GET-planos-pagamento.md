### URLs

GET https://www.vpsa.com.br/apps/api/planos-pagamento

GET https://www.vpsa.com.br/apps/api/planos-pagamento/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno 

* **id:** id do plano de pagamento (long)
* **descricao:** descrição do plano de pagamento (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/planos-pagamento

<pre>
[
   {
      "id":1,
      "descricao":"A VISTA"
   },
   {
      "id":2,
      "descricao":"3x SEM JUROS"
   }
]
</pre>