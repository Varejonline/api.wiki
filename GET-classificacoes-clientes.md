### URLs

GET https://integrador.varejonline.com.br/apps/api/classificacoes-clientes

GET https://integrador.varejonline.com.br/apps/api/classificacoes-clientes/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da classificação (long)
* **nome:** nome da classificação (String)
* **idsTerceiros:** ids dos terceiros inclusos na classificação (array) [Vide API de Terceiros]

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/classificacao-clientes

<pre>
[
  {
     "id":1,
     "nome":"PADRÃO",
     "idsTerceiros":[1,12,11,5,10,15,9]
  }
]
</pre>