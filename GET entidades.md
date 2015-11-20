### URLs

GET https://integrador.varejonline.com.br/apps/api/entidades

GET https://integrador.varejonline.com.br/apps/api/entidades/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id:** id da entidade (long)
* **nome:** nome da entidade (string)
* **modalidadeTributacao:** modalidade de tributação da empresa. Pode assumir os seguintes valores: SIMPLES_NACIONAL, LUCRO_PRESUMIDO, LUCRO_REAL, LUCRO_ARBITRADO, IMUNE, PESSOA_FISICA, ISENTO, PESSOA_FISICA (string)
* **ativa:** indica se a entidade está ativa (boolean)
* **idEmpresa:** id da empresa à qual a entidade pertence (long)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/entidades?inicio=0&quantidade=3

<pre>
[
  {
      "id": 1,
      "nome": "Varejonline LTDA",
      "modalidadeTributacao":"SIMPLES_NACIONAL",
      "ativa": true,
      "idEmpresa":1
  },
  {
      "id": 2,
      "nome": "Varejonline (LUCRO ARBITRADO)",
      "modalidadeTributacao":"LUCRO_ARBITRADO",
      "ativa": false,
      "idEmpresa":1
  },
  {
      "id": 3,
      "nome": "Varejonline (LUCRO PRESUMIDO)",
      "modalidadeTributacao":"LUCRO_PRESUMIDO",
      "ativa": true,
      "idEmpresa":8
  },
]
</pre>