### URLs

GET https://www.vpsa.com.br/apps/api/entradas

GET https://www.vpsa.com.br/apps/api/entradas/:id

### Parâmetros

* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)

### Retorno
    
* **id:** identificador da entrada (long)
* **idEntidade:** identificador da entidade onde ocorreu a entrada (long)
* **tipoEntrada:** identificador do tipo da entrada(string)
* **data:** data em que a entrada foi efetuada, no formato dd-mm-aaaa(string)
* **numeroDocumento:** número do documento associado com a entrada (string)
* **valorTotal:** valor total da entrada(decimal)
* **itensDisponiveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** valor total do item (decimal)
* **itensIndisponiveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** valor total do item (decimal)
* **itensNaoEstocaveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** valor total do item (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/entradas?entidades=1

<pre>
[
   {
      "id":1,
      "data":”01-01-2013”,
      "idTerceiro":1,
      "nomeTerceiro":”DIVERSOS”,
      "nomeDocumento":”Nota Fiscal”,
      "numeroDocumento":”124578”,
      "itensDisponiveis":[{
			     "idProduto":7,
			     "descricao":"Extrato de Tomate",
			     "codigo":"2012547855447",
			     "unidade":"Unidade",
			     "quantidade":5.00
			}],
      "itensIndisponiveis":[{
			     "idProduto":8,
			     "descricao":"Feijão em Lata",
			     "codigo":"2012547859",
			     "unidade":"Unidade",
			     "quantidade":3.00
			}],
      "itensNaoEstocaveis":[{
			     "idProduto":6,
			     "descricao":"Presunto",
			     "codigo":"201254785333",
			     "unidade":"Unidade",
			     "quantidade":4.00
			}],


   },   
   {
      "id":3,
      "data":”15-12-2012”,
      "idTerceiro":1,
      "nomeTerceiro":”DIVERSOS”,
      "nomeDocumento":”Nota Fiscal”,
      "numeroDocumento":”456789”,
      "itensDisponiveis":[{
			     "idProduto":7,
			     "descricao":"Extrato de Tomate",
			     "codigo":"2012547855447",
			     "unidade":"Unidade",
			     "quantidade":5.00
			}],
      "itensIndisponiveis":[{
			     "idProduto":8,
			     "descricao":"Feijão em Lata",
			     "codigo":"2012547859",
			     "unidade":"Unidade",
			     "quantidade":3.00
			}],
      "itensNaoEstocaveis":[{
			     "idProduto":6,
			     "descricao":"Presunto",
			     "codigo":"201254785333",
			     "unidade":"Unidade",
			     "quantidade":4.00
			}],


   }
]
</pre>