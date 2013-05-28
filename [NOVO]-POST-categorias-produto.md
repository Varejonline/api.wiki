### URL

POST https://www.vpsa.com.br/apps/api/categorias-produtos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da categoria produto (string)
* **classificacao:** classificacao da categoria de produto, podendo assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, CONSUMO, INSUMO (string)
* **unidadePadrao:** nome da unidade principal da categoria produto (string)
* **metodoControle:** metodo de controle da categoria de produto, podendo assumir um dos seguintes valores:ESTOCAVEL,LOTE,SERIE,NAO_ESTOCAVEL (string)
* **origem:** origem da categoria de produto, podendo assumir valores de 0 a 7 (inteiro)


### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da categoria gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/categorias-produto

'Content-Type'='application/json'

<pre>
[
   {
      "nome":"CATEGORIA LIMPEZA",
      "classificacao":"REVENDA",
      "unidadePadrao":"CAIXA",
      "metodoControle":"ESTOCAVEL",
      "origem":0
   }
]
</pre>