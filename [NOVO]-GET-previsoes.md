### URL

GET https://www.vpsa.com.br/apps/api/previsoes

### Parâmetros

* **desde:** OBRIGATÓRIO [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** OBRIGATÓRIO [veja o filtro de datas] (Filtro-de-Datas)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **idTerceiro:** id do relacionado à previsão (long)
* **idEntidade:** id da entidade à qual a previsão pertence (long)
* **valor:** valor da previsão (decimal)
* **data:** data da previsão (string)
* **tipoDocumento:** tipo de documento da previsão (string)
* **realizada:** indica se esta previsão foi realizada (boolean)
* **tipoOperacao:** indica se a operação é de "PAGAMENTO" ou "RECEBIMENTO"  (string)
* **contaContabilPrevisao:** conta contábil utilizada na previsão (string)
* **classificacoesContabeis:** classificações contábeis que indicam como a conta a pagar está distribuida nas despesas ou custos da empresa.
 * **contaContabil:** conta contabil onde foi lançado a despesa/custo(string)
 * **porcentagemApropriada:** porcentagem da conta a pagar a ser apropriado na conta contábil(string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/previsoes?desde=01-01-2013&ate=30-04-2013

<pre>
[
   {
      "idTerceiro":46,
      "idEntidade":7,
      "valor":4500.0,
      "data":"20-02-2013",
      "tipoDocumento":"NOTA FISCAL",
      "tipoOperacao":"PAGAMENTO",
      "realizada":false,
      "contaContabilPrevisao":"13102 - CONTAS A RECEBER DIVERSAS",
      "classificacoesContabeis":[
          {
              "contaContabil":"41201 - VENDAS DE PRODUTOS",
              "valorApropriado":100.0
          }
      ]
   }
]
</pre>