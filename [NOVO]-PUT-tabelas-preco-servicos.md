### URL

PUT https://www.vpsa.com.br/apps/api/tabelas-preco/{idTabelaPreco}/servicos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idServico:** id do serviço (inteiro)
* **preco:** preço a ser definido do serviço.(numérico)

### Retorno

Será retornado o id do serviço que teve o preço definido.

Sucesso:
* HTTP STATUS 200 – OK
* Body: id da categoria gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

PUT https://www.vpsa.com.br/apps/api/tabelas-preco/425/servicos

<pre>
[
   {
      "idServico":23,
      "preco":780.0
   },
   {
      "idServico":74,
      "preco":65.0
   }
]
</pre>