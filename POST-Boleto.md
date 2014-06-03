### URL

POST https://www.vpsa.com.br/apps/api/boletos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idContaReceber:** id da conta a receber para a qual deseja-se emitir um boleto. A conta a receber tem que estar aberta (não-baixada) e não possuir um boleto já emitido para ela. (long) _(obrigatório)_
* **idCarteiraCobranca:** id da carteira de cobrança a ser utilizada. A carteira de cobrança tem que estar habilitada no sistema se for para cobrança registrada. (string) _(obrigatório)_


### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id da categoria gerada.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos] (Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

POST https://www.vpsa.com.br/apps/api/categorias-produto

'Content-Type'='application/json'

<pre>
   {
      "nome":"CATEGORIA LIMPEZA",
      "classificacao":"REVENDA",
      "unidade":"CAIXA",
      "metodoControle":"ESTOCAVEL",
      "origem":0,
      "ativo":true
   }
</pre>


### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 201 – CREATED
* Body:


<pre>
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operação realizada com sucesso."
}
</pre>

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
<pre>
{
      "idRecurso": 0,
      "codigoMensagem": 51,
      "mensagem": "Carteira de cobrança não habilitada"
}
</pre>
