### URL

POST https://www.vpsa.com.br/apps/api/provisoes-contas

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idLancamentoPadrao:** id do Lançamento Padrão (long) _(obrigatório)_
* **idEntidade:** id da Entidade onde será feito o lançamento (long)  _(obrigatório)_
* **idTerceiro:** id do Terceiro para o qual será feito o lançamento (long)  _(obrigatório)_
* **historico:** histórico do lançamento (String)
* **data:**  data do lançamento (String) _(obrigatório)_
* **valor:**  valor do lançamento (decimal) _(obrigatório)_

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da provisão gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/provisoes-contas

'Content-Type'='application/json'

<pre>
{
   "idLancamentoPadrao":2,
   "idEntidade":1,
   "idTerceiro":25,
   "historico":"Fatura lançada manualmente",
   "data":"30/08/2014",
   "valor":120.50
}
</pre>