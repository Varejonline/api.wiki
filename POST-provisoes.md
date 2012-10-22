### URL

POST https://www.vpsa.com.br/apps/api/provisoes

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idLancamentoPadrao:** id do lançamento padrão em que esta provisão será baseada (long) _(obrigatório)_
* **idEntidade:** id da entidade para a qual esta provisão será feita (long) _(obrigatório)_
* **historico:**  (string)
* **data:**  data da provisão (string)
* **valor:**  valor da provisão (decimal)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da provisão gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/provisoes

'Content-Type'='application/json'

<pre>
{
   "idLancamentoPadrao":3,
   "idEntidade":1,
   "historico":"histórico da provisão",
   "data":"21-10-2012",
   "valor":123.40
}
</pre>