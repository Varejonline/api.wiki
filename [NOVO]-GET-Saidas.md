### URLs

GET https://www.vpsa.com.br/apps/api/saidas

GET https://www.vpsa.com.br/apps/api/saidas/:id

### Parâmetros

* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)

### Retorno
    
* **id:** identificador da saida (long)
* **dataAlteracao:** última data de alteração da saída, no formato dd-mm-aaaa hh:mi:ss (string)
* **cancelado:** informa se a saída está cancelada (boolean)
* **idEntidade:** identificador da entidade onde ocorreu a saída (long)
* **idTerceiro:** id to terceiro utilizado (long)
* **tipoSaida:** identificador do tipo da saída: PEDIDO_VENDA, SAIDA_DIVERSA, ENTRADA_PRODUTOS, ENTRADA_DIVERSA, DEVOLUCAO_VENDA, SALDO_INICIAL, PRODUTO_COMPOSTO, BAIXA_COMPONENTES, ATENDIMENTO_REQUISICAO, TRANSFERENCIA, DEVOLUCAO_COMPRA, AJUSTE_ESTOQUE, SAIDA_PRODUTOS ou NOTA_SUBSTITUTIVA.
* **data:** data em que a saída foi efetuada, no formato dd-mm-aaaa(string)
* **dataEmissao:** data em que a saída foi emitida, no formato dd-mm-aaaa(string)
* **numeroDocumento:** número do documento da Saída (String)
* **valorTotal:** valor total da saída (decimal)
* **mercadorias:** lista de mercadorias registradas na saída, cada uma contendo:
	* **idProduto:** id do produto (long)
	* **unidade:** unidade utilizada na saída (string)
	* **quantidade:** quantidade da mercadoria (decimal)
	* **valorTotal:** valor total das mercadorias registradas (decimal)
* **servicos:** lista de serviços registrados na saída, cada um contendo:
	* **idServico:** id do serviço (long)
	* **unidade:** unidade utilizada na saída (string)
	* **quantidade:** quantidade do serviço (decimal)
	* **valorTotal:** valor total dos serviços registrados (decimal)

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
      "tipoEntrada": "TRANSFERENCIA",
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