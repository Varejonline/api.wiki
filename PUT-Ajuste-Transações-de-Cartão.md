Endpoint para ajuste de transações de cartão.

Por vezes as operadoras de cartão realizam a redistribuição de dízimas em uma parcela diferente da distribuição realizada no sistema, em outros casos, a data de recebimento prevista de uma transação ocorre em data diferente daquela calculada pelo sistema. Nesses casos, pode ser utilizado este endpoint para ajuste dos parâmetros de recebimento.

O endpoint permite que sejam ajustados os valores das parcelas e seus vencimentos, sendo assegurado o valor total da operação de pagamento.

Serão rejeitadas solicitações onde:

* Existam transações já baixadas/recebidas na operação.
* O número de parcelas da requisição for diferente do número de parcelas registradas no sistema.
* O valor total bruto da requisição não corresponda ao valor total bruto registrado no sistema.
* O valor total das parcelas não corresponda ao valor total da capa, tanto para líquido quanto para bruto. 
* Alguma parcela tenha valores bruto ou líquido inválidos: Menores ou iguais à zero
* Não tenha sido enviado algum campo obrigatório na requisição.

### URL

> PUT https://integrador.varejonline.com.br/apps/api/transacao-cartao/ajuste

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nsu:** NSU da operação de pagamento (string) _(obrigatório)_
* **unidade:** sigla da unidade de medida utilizada pelos produtos desta categoria (string) _(obrigatório)_
* **origem:** número de 0 a 7 que representa a origem a ser sugerida aos produtos da categoria, segundo a tabela da receita federal (long) _(obrigatório)_ [veja a lista de Origens] (Origens-de-Mercadoria)
* **categoriaPai:** lista de ids das categorias de produtos pai, caso a nova categoria a ser criada for uma subcategoria de outras categorias de produtos já existente(long) _(opcional)_
* **classificacao:** classificação a ser sugerida aos produtos desta categoria, que indica a finalidade para a qual eles serão utilizados. Pode assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string) _(obrigatório)_
* **metodoControle:** método de controle de estoque a ser sugerido aos produtos associados à categoria, podendo assumir um dos seguintes valores: ESTOCAVEL, LOTE, SERIE, NAO_ESTOCAVEL (string) _(obrigatório)_
* **ativo:** indica se a categoria de produto está ativa ou não. Se não for informado, é mantido o status atual do produto. (boolean) _(opcional)_

### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id da categoria atualizada.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos] (Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/categorias-produto/1

'Content-Type'='application/json'

```javascript
   {
      "nome":"CATEGORIA LIMPEZA",
      "classificacao":"REVENDA",
      "unidade":"CAIXA",
      "metodoControle":"ESTOCAVEL",
      "origem":0,
      "ativo":true
   }
```


### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 200 – OK
* Body:
```javascript
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operação realizada com sucesso."
}
```

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
```javascript
{
      "idRecurso": 0,
      "codigoMensagem": 51,
      "mensagem": "Categoria sem nome"
}
```