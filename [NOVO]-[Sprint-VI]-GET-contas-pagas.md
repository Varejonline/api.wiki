Estas são as contas que a empresa já pagou. Quando uma conta é paga, ela sai da listagem de contas a pagar e passa a ser exibida nesta API.

### Changelog
[PENDENTE]
* Inclusão dos campos "numeroDocumento" e "tipoDocumento".

### URLs

GET https://www.vpsa.com.br/apps/api/contas-pagas

GET https://www.vpsa.com.br/apps/api/contas-pagas/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **desde:** dataVencimento inicial, [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** dataVencimento final, [veja o filtro de datas] (Filtro-de-Datas)

### Retorno

* **id:** id da conta (long)
* **idTerceiro:** id do terceiro a quem a conta foi paga (long)
* **valor:** valor da conta (decimal)
* **dataVencimento:** data de vencimento da conta (string)
* **numeroParcela:** número desta parcela (long)
* **totalParcelas:** número total de parcelas (long)
* **numeroDocumento:** número de documento da conta (string)
* **tipoDocumento:** tipo de documento da conta (string)
* **valorBaixado:** valor pago ao terceiro (decimal)
* **dataBaixa:** data em que foi dada a baixa da conta (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/contas-pagas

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
      "tipoDocumento":"BOLETO",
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
      "numeroDocumento":"248",
      "tipoDocumento":"NOTA FISCAL",
      "valorBaixado":850.0,
      "dataBaixa":"03-08-2012"
    }
]
</pre>