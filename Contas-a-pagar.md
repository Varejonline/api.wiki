###Endereços

>https://www.vpsa.com.br/apps/api/contas-pagar

>https://www.vpsa.com.br/apps/api/contas-pagar/{idConta}

###Parametros

* idConta: id da conta.

###Retorno
<pre>
[

   {

      "id":331,

      "idTerceiro":12,

      "valor":5834.72,

      "dataVencimento":"06-07-2012",

      "numeroParcela":1,

      "totalParcelas":2

   },

   {

      "id":332,

      "idTerceiro":12,

      "valor":850.0,

      "dataVencimento":"06-08-2012",

      "numeroParcela":2,

      "totalParcelas":2

   }

]

</pre>

* id: id da conta (long)

* idTerceiro: id do terceiro a quem a conta será paga (long)

* valor: valor da conta (decimal)

* dataVencimento: data de vencimento da conta (string)

* numeroParcela: número desta parcela (long)

* totalParcelas: número total de parcelas (long)


###Exemplo de uso

>https://www.vpsa.com.br/api <https://www.vpsa.com.br/vpsa/rest/externo/>
/contas-pagar

>https://www.vpsa.com.br/api <https://www.vpsa.com.br/vpsa/rest/externo/>
/contas-pagar/1

###Veja Também
[Filtro de Datas](Filtro de Datas)