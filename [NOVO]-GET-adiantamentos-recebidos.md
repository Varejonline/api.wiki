### URLs

GET https://www.vpsa.com.br/apps/api/adiantamentos-recebidos

GET https://www.vpsa.com.br/apps/api/adiantamentos-recebidos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **terceiro:** parâmetro de filtragem de adiantamentos por terceiro (long)

### Retorno

* **id:** id do adiantamento (long)
* **idEntidade:** id da entidade do adiantamento (long)
* **idTerceiro:** id do terceiro do adiantamento (long)
* **disponivel:** chave para verificar se o adiantamento pode ser utilizado (boolean)
* **excluido:** chave para verificar se o adiantamento foi excluído (boolean)
* **valorTotal:** valor total (valor de criação) do adiantamento (decimal)
* **valorDisponivel:** valor disponível (diferença entre o valor total e o já utilizado) do adiantamento (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/adiantamentos-recebidos

<pre>
[
   {
      "id":10,
      "idEntidade":2,
      "idTerceiro":12,
      "disponivel":true,
      "excluido":false,
      "valorTotal":947.5,
      "valorDisponivel":510
   },
   {
      "id":12,
      "idEntidade":1,
      "idTerceiro":12,
      "disponivel":false,
      "excluido":true,
      "valorTotal":437.5,
      "valorDisponivel":0
   }
]
</pre>