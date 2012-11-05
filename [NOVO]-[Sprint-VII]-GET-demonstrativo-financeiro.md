### URL

GET https://www.vpsa.com.br/apps/api/planos-gerenciais/:id/demonstrativo-financeiro

### Parâmetros

* **id:** id do plano gerencial do qual se deseja obter o demonstrativo (long)
* **desde:** data inicial para cálculo do saldo financeiro, [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** data final para cálculo do saldo financeiro, [veja o filtro de datas] (Filtro-de-Datas)
* **terceiro:** terceiro a ser considerado no cálculo do saldo financeiro (long)

### Retorno

* **nivel:** nível da conta do plano gerencial (string)
* **nome:** nome da conta do plano gerencial (string)
* **saldo:** movimentação financeira da conta no período solicitado (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/planos-gerenciais/1/demonstrativo-financeiro

<pre>
[
   {
      "nivel":"100.119",
      "nome":"ADIANTAMENTOS",
      "saldo":-704.5
   },
   {
      "nivel":"100.119.164",
      "nome":"ADIANTAMENTOS DE CLIENTES DIVERSOS",
      "saldo":243.0
   },
   {
      "nivel":"100.119.201",
      "nome":"DEVOL. ADTOS FORNECEDORES",
      "saldo":-947.5
   }
]
</pre>