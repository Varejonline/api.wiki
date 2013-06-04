### URL

POST https://www.vpsa.com.br/apps/api/categorias-produto

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da categoria produto (string)
* **classificacao:** classificacao da categoria de produto, podendo assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, CONSUMO, INSUMO (string)
* **unidadePadrao:** nome da unidade principal da categoria produto, podendo assumir um dos seguintes valores:UNIDADE,LITRO,PECA,CAIXA,METRO,METRO_QUADRADO,METRO_CUBICO,CENTIMETRO,QUILOGRAMA,PACOTE,ROLO,TONELADA (string)
* **metodoControle:** metodo de controle da categoria de produto, podendo assumir um dos seguintes valores:ESTOCAVEL,LOTE,SERIE,NAO_ESTOCAVEL (string)
* **origem:** origem da categoria de produto, podendo assumir valores de 0 a 7 (inteiro)
sendo o valor 0: Nacional, exceto as indicadas nos códigos 3 a 5.
sendo o valor 1:Estrangeira - Importação direta, exceto a indicada no código 6.
sendo o valor 2:Estrangeira - Adquirida no mercado interno, exceto a indicada no código 7.
sendo o valor 3:Nacional, mercadoria ou bem com Conteúdo de Importação superior a 40% (quarenta por cento).
sendo o valor 4:Nacional, cuja produção tenha sido feita em conformidade com os processos produtivos básicos de que tratam o Decreto-Lei nº 288/67, e as Leis nº 8.248/91, 8.387/91, 10.176/01 e 11 . 4 8 4 / 0 7.
sendo o valor 5:Nacional, mercadoria ou bem com Conteúdo de Importação inferior ou igual a 40% (quarenta por cento).
sendo o valor 6:Estrangeira - Importação direta, sem similar nacional, constante em lista de Resolução CAMEX.
sendo o valor 7:Estrangeira - Adquirida no mercado interno, sem similar nacional, constante em lista de Resolução CAMEX.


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