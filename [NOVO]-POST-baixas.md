### URL

POST https://www.vpsa.com.br/apps/api/baixas

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idContaBaixar:** id da conta a pagar ou a receber que será alvo da baixa (long) _(obrigatório)_
* **codigoContaDisponibilidade:** código da conta disponibilidade na qual será efetuada a baixa (string) _(obrigatório)_
* **valor:**  valor da baixa (decimal) _(obrigatório)_
* **data:**  data da baixa (string) _(obrigatório)_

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
   "idContaBaixar":278,
   "codigoContaDisponibilidade":"947-1",
   "valor":2494.34,
   "data":"29-10-2012"
}
</pre>