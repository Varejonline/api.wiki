### URLs

GET https://www.vpsa.com.br/apps/api/entradas

GET https://www.vpsa.com.br/apps/api/entradas/:id

### Parâmetros

* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno
    
* **id:** identificador da entrada (long)
* **idEntidade:** identificador da entidade onde ocorreu a entrada (long)
* **tipoEntrada:** identificador do tipo da entrada: TRANSFERENCIA, PRODUTO_COMPOSTO, COMPRA, DEVOLUCAO_VENDA, SALDO_INICIAL, ENTRADA_PRODUTOS, AJUSTE_ESTOQUE, ENTRADA_DIVERSA(string)
* **data:** data em que a entrada foi efetuada, no formato dd-mm-aaaa(string)
* **numeroDocumento:** número do documento associado com a entrada (string)
* **valorTotal:** valor total da entrada(decimal)
* **itensDisponiveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** código do item disponível (string)
	* **valorTotal:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcms:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIpi:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalOutrosCustos:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalCofins:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalPis:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcmsSt:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalDesconto:** quantidade vendida do produto na unidade informada (decimal)
* **itensIndisponiveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** código do item indisponível (string)
	* **valorTotal:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcms:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIpi:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalOutrosCustos:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalCofins:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalPis:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcmsSt:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalDesconto:** quantidade vendida do produto na unidade informada (decimal)
* **itensNaoEstocaveis:** lista de itens disponíveis da entrada, cada um contendo:
	* **idProduto:** id do produto (long)
	* **descricao:** descrição do produto (string)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **codigo:** código do item não estocável (string)
	* **valorTotal:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcms:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIpi:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalOutrosCustos:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalCofins:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalPis:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalIcmsSt:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotalDesconto:** quantidade vendida do produto na unidade informada (decimal)

### Exemplo

GET https://www.vpsa.com.br/apps/api/entradas?entidades=1

<pre>
[
   {
      "id":1,
      "tipoEntrada": "COMPRA",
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
			     "quantidade":5.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],
      "itensIndisponiveis":[{
			     "idProduto":8,
			     "descricao":"Feijão em Lata",
			     "codigo":"2012547859",
			     "unidade":"Unidade",
			     "quantidade":3.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],
      "itensNaoEstocaveis":[{
			     "idProduto":6,
			     "descricao":"Presunto",
			     "codigo":"201254785333",
			     "unidade":"Unidade",
			     "quantidade":4.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],


   },   
   {
      "id":3,
      "data":”15-12-2012”,
      "idTerceiro":1,
      "tipoEntrada": "TRANSFERENCIA",
      "nomeTerceiro":”DIVERSOS”,
      "nomeDocumento":”Nota Fiscal”,
      "numeroDocumento":”456789”,
      "itensDisponiveis":[{
			     "idProduto":7,
			     "descricao":"Extrato de Tomate",
			     "codigo":"2012547855447",
			     "unidade":"Unidade",
			     "quantidade":5.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],
      "itensIndisponiveis":[{
			     "idProduto":8,
			     "descricao":"Feijão em Lata",
			     "codigo":"2012547859",
			     "unidade":"Unidade",
			     "quantidade":3.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],
      "itensNaoEstocaveis":[{
			     "idProduto":6,
			     "descricao":"Presunto",
			     "codigo":"201254785333",
			     "unidade":"Unidade",
			     "quantidade":4.00,
                             "valorTotal":10.00,
                             "valorTotalIcms":1.70,
                             "valorTotalIpi":0.00,
                             "valorTotalOutrosCustos":0.00,
                             "valorTotalCofins":0.00,
                             "valorTotalPis":0.00,
                             "valorTotalIcmsSt":0.00,
                             "valorTotalDesconto":0.00
			}],


   }
]
</pre>