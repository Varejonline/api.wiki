Estas são as contas a receber da empresa. Estão aqui tanto as contas que a empresa já recebeu quanto as que ela ainda não recebeu.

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
* **dataAlteração:** última data de alteração da conta a receber, no formato dd/mm/aaaa hh:mi:ss (string)
* **idEntidade:** id da entidade que será recebida (long)
* **idTerceiro:** id do terceiro de quem a conta será recebida (long)
* **valor:** valor da conta (decimal)
* **dataVencimento:** data de vencimento da conta (string)
* **dataEmissao:** data de emissao da conta (string)
* **numeroParcela:** número desta parcela (long)
* **totalParcelas:** número total de parcelas (long)
* **numeroDocumento:** número de documento da conta (string)
* **tipoDocumento:** tipo de documento da conta (string)
* **baixada:** indica se já foi dada a baixa da conta (boolean)
* **valorBaixado:** valor pago pelo terceiro (decimal)
* **dataBaixa:** data em que foi dada a baixa da conta (string)
* **contaContabilDebito:** conta contabil que indica o recebimento da conta no ativo da empresa
* **classificacoesContabeis:** classificacoes contabeis que indicam como a conta a receber está distribuida nas receitas da empresa.
 * **contaContabil:** conta contabil onde foi lançado a receita (string)
 * **porcentagemApropriada:** porcentagem da conta a receber a ser apropriado na conta contábil(string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/contas-receber

<pre>
[
   {
      "id":331,
      "dataAlteração":"19-06-2012 15:28:05",
      "idEntidade":2,
      "idTerceiro":12,
      "valor":5834.72,
      "dataVencimento":"06-07-2012",
      "dataEmissao":"01-06-2012",
      "numeroParcela":1,
      "totalParcelas":2,
      "numeroDocumento":"00332187300000002940",
      "tipoDocumento":"BOLETO",
      "baixada":true,
      "valorBaixado":5834.72,
      "dataBaixa":"05-07-2012",
      "contaContabilDebito":"13102 - CONTAS A RECEBER DIVERSAS",
      "classificacoesContabeis":[
         {
            "contaContabil":"41201 - VENDAS DE PRODUTOS",
            "porcentagemApropriada":100.0
         }
      ]
   },
   {
      "id":332,
      "dataAlteração":"12-01-2011 13:45:15",
      "idEntidade":2,
      "idTerceiro":12,
      "valor":850.0,
      "dataVencimento":"06-08-2012",
      "dataEmissao":"01-06-2012",
      "numeroParcela":2,
      "totalParcelas":2,
      "numeroDocumento":"248",
      "tipoDocumento":"NOTA FISCAL",
      "baixada":false,
      "contaContabilDebito":"13102 - CONTAS A RECEBER DIVERSAS",
      "classificacoesContabeis":[
         {
            "contaContabil":"41201 - VENDAS DE PRODUTOS",
            "porcentagemApropriada":100.0
         }
      ]
   }
]
</pre>