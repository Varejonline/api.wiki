API para consulta de apurações de comissão. Somente são retornados registros gerados com tipo de apuração: por vendedor.

### URLs

GET https://www.vpsa.com.br/apps/api/comissao

### Parâmetros

* **desde:** Data de início considerado na filtragem das vendas associadas à apuração, [veja o filtro de datas] (Filtro-de-Datas) [Obrigatório]
* **ate:** Data de fim considerado na filtragem das vendas associadas à apuração, [veja o filtro de datas] (Filtro-de-Datas) [Obrigatório]
* **representantes:** Lista de representantes que realizaram as vendas associadas à apuração [veja como funciona este filtro] (Filtro-de-Representantes)
* **entidades:** Lista de entidades onde foram realizadas as vendas associadas à apuração [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **id:** id da conta (long)
* **composicaoValorBaixado:** mostra como o pagamento foi dividido entre cartão, cheque, dinheiro ou outras formas de pagamento
 * **dinheiro:** valor pago em dinheiro (decimal)
 * **cheque:** valor pago em cheque(decimal)
 * **cartao:** valor pago em cartão(decimal)
 * **outros:** valor pago em outras formas de pagamento(decimal)
* **contaContabilCredito:** conta contabil que indica o pagamento da conta no passivo da empresa

### Exemplo

GET https://www.vpsa.com.br/apps/api/comissao?desde=01/03/2015&ate=31/03/2015

<pre>
[
   {
      "id":331,
      "dataAlteração":"19-06-2012 15:28:05",
      "idEntidade":2,
      "idTerceiro":12,
      "valor":5734.72,
      "dataVencimento":"06-07-2012",
      "dataEmissao":"01-06-2012",
      "numeroParcela":1,
      "totalParcelas":2,
      "valorTotalParcelas":5834.72,
      "valorTotalRetencoes":0,
      "idOperacaoFinanceira":35,
      "numeroDocumento":"00332187300000002940",
      "tipoDocumento":"BOLETO",
      "baixada":true,
      "valorBaixado":5834.72,
      "dataBaixa":"05-07-2012"
      "composicaoValorBaixado":[
          "dinheiro":834.72,
          "cheque":0,
          "cartao":5000.00,
          "outros":0
      ]
      "contaContabilCredito":"22601 - CONTAS A PAGAR DIVERSAS",
      "classificacoesContabeis":[
         {
            "contaContabil":"11215 - CAIXA DESPESAS DIARIAS"",
            "porcentagemApropriada":100.0
         }
      ]
   },
   {
      "id":332,
      "dataAlteração":"24-02-2013 08:44:11",
      "idEntidade":2,
      "idTerceiro":12,
      "valor":100.0,
      "dataVencimento":"06-08-2012",
      "dataEmissao":"01-06-2012",
      "numeroParcela":2,
      "totalParcelas":2,
      "valorTotalParcelas":5834.72,
      "valorTotalRetencoes":0,
      "idOperacaoFinanceira":35,
      "numeroDocumento":"248",
      "tipoDocumento":"NOTA FISCAL",
      "baixada":false,
      "contaContabilCredito":"22601 - CONTAS A PAGAR DIVERSAS",
      "classificacoesContabeis":[
         {
            "contaContabil":"11215 - CAIXA DESPESAS DIARIAS"",
            "porcentagemApropriada":100.0
         }
      ]
   }
]
</pre>