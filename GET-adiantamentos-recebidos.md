### URLs

GET https://integrador.varejonline.com.br/apps/api/adiantamentos-recebidos

GET https://integrador.varejonline.com.br/apps/api/adiantamentos-recebidos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **terceiro:** parâmetro de filtragem de adiantamentos por terceiro (long)
* **desde:** Data de início considerado na filtragem dos adiantamentos, [veja o filtro de datas] (Filtro-de-Datas) 
* **ate:** Data de fim considerado na filtragem dos adiantamentos, [veja o filtro de datas] (Filtro-de-Datas) 
* **tipo:** Tipo do adiantamento recebido buscado (1 - Cliente, 2 - Fornecedor, 3 - Funcionário, 4 - Sócio) (int)

### Retorno

* **id:** id do adiantamento (long)
* **idEntidade:** id da entidade do adiantamento (long)
* **idTerceiro:** id do terceiro do adiantamento (long)
* **disponivel:** chave para verificar se o adiantamento pode ser utilizado (boolean)
* **excluido:** chave para verificar se o adiantamento foi excluído (boolean)
* **valorTotal:** valor total (valor de criação) do adiantamento (decimal)
* **valorDisponivel:** valor disponível (diferença entre o valor total e o já utilizado) do adiantamento (decimal)
* **tipo:** Tipo do adiantamento recebido (1 - Cliente, 2 - Fornecedor, 3 - Funcionário, 4 - Sócio) (int)
* **dataAdiantamento:** data em que o adiantamento foi gerado, no formato dd-mm-aaaa (string).

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/adiantamentos-recebidos

<pre>
[
   {
      "id":10,
      "idEntidade":2,
      "idTerceiro":12,
      "disponivel":true,
      "excluido":false,
      "valorTotal":947.5,
      "valorDisponivel":510,
      "dataAdiantamento":"26-02-2015",
      "tipo":3
   },
   {
      "id":12,
      "idEntidade":1,
      "idTerceiro":12,
      "disponivel":false,
      "excluido":true,
      "valorTotal":437.5,
      "valorDisponivel":0,
      "dataAdiantamento":"26-02-2015",
      "tipo":3
   }
]
</pre>