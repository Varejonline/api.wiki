Negociações de Cartão são qualquer negociação feita com a operadora de cartão cadastradas no sistema.

### URLs

GET https://www.vpsa.com.br/apps/api/negociacoes-cartao

GET https://www.vpsa.com.br/apps/api/negociacoes-cartao/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **tipoCartao:** tipo de cartão desejado, podendo assumir valores entre CREDITO,DEBITO ou OUTROS.
* **bandeiraCartao:** tipo de bandeira desejado [veja os tipos de bandeira disponíveis] (Bandeiras-de-Cartao)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id**: id da negociação do cartão (long)
* **ativo:** indica se a negociação do cartão está ativo ou não (boolean)
* **dataAlteração:** última data de alteração da negociação do cartão, no formato dd-mm-aaaa hh:mi:ss 
* **descricao:** descrição da negociação do cartão (string)
* **operadora:** nome da operadora de cartão associado a negociação de cartão (string)
* **bandeira:** nome da bandeira do cartão associado a negociação de cartão (string) [veja os tipos de bandeira disponíveis] (Bandeiras-de-Cartao)
* **tipoCartao:** tipo do cartão cadastrado na negociação de cartão (string). Os valores disponíveis são: CREDITO, DEBITO, OUTROS.

### Exemplo

GET https://www.vpsa.com.br/apps/api/negociacoes-cartao?tipoCartao=DEBITO

<pre>
[
   {
      "id":7,
      "ativo":true,
      "dataAlteracao":"12-05-2010 12:05:56",
      "descricao":"VISA DEBITO",
      "operadoradora":"CIELO",
      "bandeira":"VISA",
      "tipoCartao":"DEBITO"
   },
   {
      "id":6,
      "ativo":true,
      "dataAlteracao":"12-04-2010 11:45:20",
      "descricao":"MASTER DEBITO",
      "operadoradora":"CIELO",
      "bandeira":"MASTERCARD",
      "tipoCartao":"DEBITO"
   }
]
</pre>