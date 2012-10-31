### Changelog
[PENDENTE]
* Inclusão dos campos "numeroDocumento" e "tipoDocumento".

### URLs

GET https://www.vpsa.com.br/apps/api/contas-receber

GET https://www.vpsa.com.br/apps/api/contas-receber/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **desde:** dataVencimento inicial, [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** dataVencimento final, [veja o filtro de datas] (Filtro-de-Datas)

### Retorno

* **id:** id da conta (long)
* **idTerceiro:** id do terceiro de quem a conta será recebida (long)
* **valor:** valor da conta (decimal)
* **dataVencimento:** data de vencimento da conta (string)
* **numeroParcela:** número desta parcela (long)
* **totalParcelas:** número total de parcelas (long)
* **numeroDocumento:** número de documento da conta (string)
* **tipoDocumento:** tipo de documento da conta (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/contas-receber

<pre>
[
   {
      "id":331,
      "idTerceiro":12,
      "valor":5834.72,
      "dataVencimento":"06-07-2012",
      "numeroParcela":1,
      "totalParcelas":2,
      "numeroDocumento":"00332187300000002940",
      "tipoDocumento":"BOLETO"
   },
   {
      "id":332,
      "idTerceiro":12,
      "valor":850.0,
      "dataVencimento":"06-08-2012",
      "numeroParcela":2,
      "totalParcelas":2,
      "numeroDocumento":"248",
      "tipoDocumento":"NOTA FISCAL"
   }
]
</pre>