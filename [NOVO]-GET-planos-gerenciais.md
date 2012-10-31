### URLs

GET https://www.vpsa.com.br/apps/api/planos-gerenciais

GET https://www.vpsa.com.br/apps/api/planos-gerenciais/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id do plano gerencial (long)
* **nome:** nome do plano gerencial (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/planos-gerenciais

<pre>
[
   {
      "id":1,
      "nome":"FLUXO DE CAIXA HORIZ"
   },
   {
      "id":2,
      "nome":"RELAT\u00d3RIO DE DESPESAS"
   }
]
</pre>