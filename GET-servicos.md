### URLs

GET https://integrador.varejonline.com.br/apps/api/servicos

GET https://integrador.varejonline.com.br/apps/api/servicos/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **categoria:** id da categoria de serviço [veja a API de categorias de serviço] ([NOVO] GET categorias servico)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno 

* **id:** id do serviço (long)
* **descricao:** nome/breve descrição do serviço (string)
* **classificacao:** classificação do serviço (ISS/ICMS) (string)
* **especificacao:** detalhamento do serviço (string)
* **tempoExecucaoMinimo:** tempo de execução mínimo do serviço (long) (não obrigatório)
* **tipoServico:** código e descrição do tipo serviço (string)
* **descontoMaximo:** valor de desconto máximo do serviço (decimal)
* **precoVenda:** valor de venda (decimal) (não obrigatório)
* **categoria:** categoria do serviço (string)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/servicos

<pre>[
{
   "id":1,
   "descricao":"NOMESERVICO",
   "classificacao":"SERVICO_ICMS",
   "especificacao":"ESPECIFICACAO",
   "tempoExecucaoMinimo":999,
   "tipoServico":"CODIGO - DESCRICAO",
   "descontoMaximo":888,
   "precoVenda":456,
   "categoria":"1 - CATEGORIA"
}
]</pre>