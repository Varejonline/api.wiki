### URLs

GET https://www.vpsa.com.br/apps/api/planos-pagamento

GET https://www.vpsa.com.br/apps/api/planos-pagamento/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)


### Retorno 

* **id:** id do plano de pagamento (long)
* **descricao:** descrição do plano de pagamento (string)
* **dataAlteracao:** última data de alteração do plano de pagamento, no formato dd-mm-aaaa hh:mi:ss (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/planos-pagamento

<pre>
[
   {
      "id":1,
      "descricao":"A VISTA",
      "dataAlteracao":"21-01-2013 15:28:05"
   },
   {
      "id":2,
      "descricao":"3x SEM JUROS",
      "dataAlteracao":"11-01-2013 14:44:32"
   }
]
</pre>