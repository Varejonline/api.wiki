### URL

POST https://www.vpsa.com.br/apps/api/categorias-produto

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da categoria produto (string)

* **unidade:** sigla da unidade de medida utilizada pelo produto (string)
* **origem:** número de 0 a 7 que representa a origem a ser sugerida aos produtos da categoria, segundo a tabela da receita federal (long) [veja a lista de Origens] (Origens-de-Mercadoria)
* **categoriaPai:** id da categoria de produtos pai, caso houver alguma categoria em um nível hierárquico acima (long) OPCIONAL
* **classificacao:** classificação da categoria de produtos, que indica a finalidade para a qual seus produtos serão utilizados. Pode assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string)
* **metodoControle:** método de controle de estoque a ser sugerido aos produtos associados à categoria, podendo assumir um dos seguintes valores: ESTOCAVEL, LOTE, SERIE, NAO_ESTOCAVEL (string)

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
   {
      "nome":"CATEGORIA LIMPEZA",
      "classificacao":"REVENDA",
      "unidade":"CAIXA",
      "metodoControle":"ESTOCAVEL",
      "origem":0
   }
</pre>