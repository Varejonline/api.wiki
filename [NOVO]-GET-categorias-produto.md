### URLs

GET https://www.vpsa.com.br/apps/api/categorias-produto

GET https://www.vpsa.com.br/apps/api/categorias-produto/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id:** id da categoria de produto (long)
* **ativo:** indica se a categoria de produto está ativa ou não (boolean)
* **dataAlteracao:** última data de alteração da categoria de produto, no formato dd-mm-aaaa hh:mi:ss (string)
* **nome:** nome da categoria de produto (string)
* **origem:** número de 0 a 7 que representa a origem do produto segundo a receita federal (long) [veja a lista de Origens] (Origens)
* **unidade:** sigla da unidade de venda sugerida aos produtos associados com a categoria (string)
* **metodoControle:** método de controle de estoque do produto, podendo assumir um dos seguintes valores: ESTOCAVEL, LOTE, SERIE, NAO_ESTOCAVEL (string)
* **classificacao:** classificacao da categoria a ser sugerida a seus produtos, que indica a finalidade para a qual o produto será utilizado. Pode assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string)
* **categoriaPai:** id da categoria de produtos pai, caso houver alguma categoria em um nível hierárquico acima (long)

### Exemplo

GET https://www.vpsa.com.br/apps/api/categorias-produto

<pre>
[
   {
      "id":1,
      "nome":"CALÇADOS",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "ativo": true,
      "dataAlteracao": "31-07-2013 11:13:04"
   },
   {
      "id":2,
      "nome":"SANDÁLIAS",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "categoriaPai": 1,
      "ativo": true,
      "dataAlteracao": "31-07-2011 10:10:00"
   },
   {
      "id":3,
      "nome":"TÊNIS",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "categoriaPai": 1,
      "ativo": false,
      "dataAlteracao": "01-01-2013 02:55:14"
   },
   {
      "id":4,
      "nome":"TÊNIS NIKE",
      "origem":1,
      "metodoControle":"LOTE",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "categoriaPai": 3,
      "ativo": true,
      "dataAlteracao": "01-01-2013 02:55:13"
   },
   {
      "id":5,
      "nome":"MERCEARIA",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "ativo": true,
      "dataAlteracao": "01-01-2011 01:01:15"
   }
]</pre>