### URLs

> GET https://integrador.varejonline.com.br/apps/api/planos-pagamento

> GET https://integrador.varejonline.com.br/apps/api/planos-pagamento/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **documentoTerceiro:** Busca o plano de pagamento associado ao [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) do CNPJ informado. 


### Retorno 

* **id:** id do plano de pagamento (long)
* **descricao:** descrição do plano de pagamento (string)
* **numeroParcelas:** número de parcelas do plano de pagamento (inteiro)
* **dataAlteracao:** última data de alteração do plano de pagamento, no formato dd-mm-aaaa hh:mi:ss (string)
* **juros:** indica a porcentagem de juros a ser cobrado pelo plano de pagamento, em caso de atraso de pagamento (decimal)
* **acrescimo:** indica a porcentagem de acréscimo a ser adicionado em um pedido de venda quando o plano de pagamento é utilizado (decimal)
* **multa:** indica a porcentagem de multa a ser cobrada pelo plano depagamento, em caso de atraso de pagamento(decimal)
* **ativo:** indica o se o plano de pagamento está ativo ou inativo (booleano)
* **valorMinimoParcela:** Valor mínimo por parcela permitido (decimal)
* **periodoEntreVencimentos:** indica o período entre cada parcela (string)
    * O período define o prazo entre uma parcela e a próxima
    * Os períodos possíveis são: ANUAL, BIMESTRAL, MENSAL, TRIMESTRAL
    * Usado somente em planos de pagamento com tipoVencimentos: FIXO
* **tipoVencimentos:** indica o modelo de vencimentos do plano (string)
    * Os tipos de vencimento são: AVISTA, FIXO, VARIAVEL, ACUMULADO
    * Vencimentos com tipo FIXO, possuem um dia pré-definido de vencimento das parcelas, que são geradas de acordo com o período de vencimentos escolhido.
    * Vencimentos com tipo VARIAVEL é aquele onde existe um prazo entre parcelas, ex: 30, 60, 90 ....
    * Vencimentos com tipo ACUMULADO são iguais ao VARIAVEL, com a diferença que são faturados ao cliente diversos pedidos ao mesmo tempo, de acordo com os períodos de faturamento (não apresentados nessa API)
* **parcelas:** Llista de parcelas do plano de pagamento
    * **dia:** Dia ou prazo de vencimento da parcela, variando de acordo com o atributo tipoVencimentos (inteiro).
    * **porcentagem:** Porcentagem da parcela sobre o total do pagamento (decimal)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/planos-pagamento

```javascript
[
   {
      "id":1,
      "descricao":"A VISTA",
      "dataAlteracao":"21-01-2013 15:28:05",
      "juros": 0.0,
      "acrescimo": 0.0,
      "multa":0.0,
      "ativo":true
   },
   {
      "id":2,
      "descricao":"3x SEM JUROS",
      "dataAlteracao":"11-01-2013 14:44:32",
      "juros": 1.50,
      "acrescimo": 3.70,
      "multa":2.30,
      "ativo":false
   }
]
```