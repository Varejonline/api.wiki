### Endereços

GET https://www.vpsa.com.br/apps/api/planos-pagamento

GET https://www.vpsa.com.br/apps/api/planos-pagamento/{id}

### Parâmetros
* **id:** id do plano de pagamento.

### Retorno 
<pre>[
   {
      "id":1,
      "descricao":"A VISTA"
   },
   {
      "id":2,
      "descricao":"3x SEM JUROS"
   }
]</pre>
* **id:** id do plano de pagamento (long)
* **descricao:** descrição do plano de pagamento (string)

### Exemplo de uso 
GET https://www.vpsa.com.br/apps/api/planos-pagamento

GET https://www.vpsa.com.br/apps/api/planos-pagamento/1