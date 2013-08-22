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
* **juros:** juros do plano de pagamento (decimal)
* **acrescimo:** acréscimo do plano de pagamento (decimal)
* **multa:** multa do plano de pagamento (decimal)
* **ativo:** indica o se o plano de pagamento está ativo ou inativo (booleano)

### Exemplo

GET https://www.vpsa.com.br/apps/api/planos-pagamento

<pre>
[
   {
      "id":1,
      "descricao":"A VISTA",
      "dataAlteracao":"21-01-2013 15:28:05",
      "juros": 0.0,
      "acrescimo": 0.0,
      "multa":0.0,
      "ativo":true
   },
   {
      "id":2,
      "descricao":"3x SEM JUROS",
      "dataAlteracao":"11-01-2013 14:44:32",
      "juros": 1.50,
      "acrescimo": 3.70,
      "multa":2.30,
      "ativo":false
   }
]
</pre>