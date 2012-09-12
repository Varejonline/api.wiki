###Endereços

```
GET https://www.vpsa.com.br/apps/api/contas-pagar
```

```
GET https://www.vpsa.com.br/apps/api/contas-pagar/{id}
```

###Parametros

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

* id: id da conta (long)
* idTerceiro: id do terceiro a quem a conta será paga (long)
* valor: valor da conta (decimal)
* dataVencimento: data de vencimento da conta (string)
* numeroParcela: número desta parcela (long)
* totalParcelas: número total de parcelas (long)


###Exemplo de uso
```
GET https://www.vpsa.com.br/apps/api/contas-pagar
```
```
GET https://www.vpsa.com.br/apps/api/contas-pagar/1
```

###Veja Também
[Filtro de Datas](wiki/Filtro de Datas)