### Endereços
```
GET https://www.vpsa.com.br/apps/api/contas-recebidas
```
```
GET https://www.vpsa.com.br/apps/api/contas-recebidas/{idConta}
```

### Parametros

* **idConta:** id da conta.

### Retorno
<pre>
[
   {
      "id":331,
      "idTerceiro":12,
      "valor":5834.72,
      "dataVencimento":"06-07-2012",
      "numeroParcela":1,
      "totalParcelas":2,
      "valorBaixado":5834.72,
      "dataBaixa":"05-07-2012"
   },
   {
      "id":332,
      "idTerceiro":12,
      "valor":850.0,
      "dataVencimento":"06-08-2012",
      "numeroParcela":2,
      "totalParcelas":2,
      "valorBaixado":850.0,
      "dataBaixa":"04-08-2012"
    }
]
</pre>
* id: id da conta (long)
* idTerceiro: id do terceiro de quem a conta foi recebida (long)
* valor: valor da conta (decimal)
* dataVencimento: data de vencimento da conta (string)
* numeroParcela: número desta parcela (long)
* totalParcelas: número total de parcelas (long)
* valorBaixado: valor pago pelo terceiro (decimal)
* dataBaixa: data em que foi dada a baixa da conta (string)

### Exemplo de uso
```
GET https://www.vpsa.com.br/apps/api/contas-recebidas
```
```
GET https://www.vpsa.com.br/apps/api/contas-recebidas/1
```

###Veja Também
[Filtro de Datas](Filtro-de-Datas)