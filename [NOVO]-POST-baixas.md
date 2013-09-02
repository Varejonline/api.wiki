### URL

POST https://www.vpsa.com.br/apps/api/baixas

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idContaBaixar:** id da conta a pagar ou a receber que será alvo da baixa (long) _(obrigatório)_
* **codigoContaDisponibilidade:** código da conta disponibilidade na qual será efetuada a baixa (string) _(obrigatório)_
* **valor:**  valor da baixa (decimal) _(obrigatório)_
* **data:**  data da baixa (string) _(obrigatório)_
* **formaPagamento:** indica como o pagamento será dividido entre cartão, cheque, dinheiro ou adiantamento
 * **dinheiro:** forma de pagamento em dinheiro 
  * ** * **valor:**** valor pago em dinheiro (decimal)
 * **cheques:** forma de pagamento em cheques
  * **idTerceiroTitular:** terceiro relacionado ao cheque (long) _(obrigatório)_
  * **agencia:** agencia do banco relacionado ao cheque  (string)
  * **nroBanco:** numero do banco relacionado ao cheque  (string)
 * **numeroCheque:** numero do cheque  (long)
 * * **codigoCheque:** numero do cheque  (long)
 * * **contaCorrente:** numero do cheque  (long)
 * * **dataVencimento:** numero do cheque  (long)
 * * **valor:** valor pago em dinheiro (decimal)
 * **cartoes:** valor pago em cartão(decimal)
 * * **idNegociacao:** valor pago em dinheiro (decimal)
 * * **numeroParcelas:** valor pago em dinheiro (decimal)
 * * **valor:** valor pago em dinheiro (decimal)
 * **adiantamentos:** valor pago em outras formas de pagamento(decimal)
 * * **idAdiantamento:** valor pago em dinheiro (decimal)
 * * **valor:** valor pago em dinheiro (decimal)


### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da baixa gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/baixas

'Content-Type'='application/json'

<pre>
{
   "idContaBaixar":6,
   "codigoContaDisponibilidade":"947-1",
   "data":"30/08/13",
   "formaPagamento":{
      "dinheiro":{
         "valor":5
      },
      "cheques":[
         {
            "idTerceiroTitular":8395,
            "codigoCheque":"121324878946587",
            "dataVencimento":"31/08/2013",
            "valor":10
         },
         {
            "idTerceiroTitular":1,
            "agencia":"1231",
            "nroBanco":"57894",
            "numeroCheque":1,
            "contaCorrente":"546878",
            "dataVencimento":"31/08/2013",
            "valor":10
         }
      ],
      "cartoes":[
         {
            "idNegociacao":1,
            "numeroParcelas":1,
            "valor":10
         }
      ],
      "adiantamentos":[
         {
            "idAdiantamento":45,
            "valor":1
         }
      ]
   }
}
</pre>