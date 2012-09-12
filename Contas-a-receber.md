### Endereços

GET https://www.vpsa.com.br/apps/api/contas-receber

GET https://www.vpsa.com.br/apps/api/contas-receber/{id}

### Parametros

* **id:** id da conta.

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

* **id:** id da conta (long)
* **idTerceiro:** id do terceiro de quem a conta será recebida (long)
* **valor:** valor da conta (decimal)
* **dataVencimento:** data de vencimento da conta (string)
* **numeroParcela:** número desta parcela (long)
* **totalParcelas:** número total de parcelas (long)

### Exemplo de uso

GET https://www.vpsa.com.br/apps/api/contas-receber

GET https://www.vpsa.com.br/apps/api/contas-receber/1

###Veja Também
[Filtro de Datas](Filtro-de-Datas)