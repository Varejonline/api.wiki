### URL

POST https://www.vpsa.com.br/apps/api/categorias-servico

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da categoria serviço(string)
* **classificacao:** classificacao da categoria de serviço, podendo assumir um dos seguintes valores: SERVICO_ISS, SERVICO_ICMS (string)
* **unidadePadrao:** nome da unidade principal da categoria produto, podendo assumir um dos seguintes valores:UNIDADE,LITRO,PECA,CAIXA,METRO,METRO_QUADRADO,METRO_CUBICO,CENTIMETRO,QUILOGRAMA,PACOTE,ROLO,TONELADA (string)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da categoria gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/categorias-servico

'Content-Type'='application/json'

<pre>
[
   {
      "nome":"CATEGORIA SERVIÇO",
      "classificacao":"SERVICO_ISS",
      "unidadePadrao":"CAIXA"
   }
]
</pre>