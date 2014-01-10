### URLs

GET https://www.vpsa.com.br/apps/api/saidas

GET https://www.vpsa.com.br/apps/api/saidas/:id

### Parâmetros

* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)

### Retorno
    
* **id:** identificador da entrada (long)
* **dataAlteracao:** data em que a entrada foi efetuada, no formato dd-mm-aaaa hh:mi:ss(string)
* **cancelado:** indicador se a saida esta cancelada sim ou não(booleano)
* **idEntidade:** identificador da entidade onde ocorreu a entrada (long)
* **idTerceiro:** id do terceiro associado com o documento de saída (long)
* **tipoSaida:** identificador do tipo da saida: TRANSFERENCIA, PRODUTO_COMPOSTO, COMPRA, DEVOLUCAO_VENDA, SALDO_INICIAL, ENTRADA_PRODUTOS, AJUSTE_ESTOQUE, ENTRADA_DIVERSA(string)
* **data:** data em que a saida foi efetuada, no formato dd-mm-aaaa hh:mi:ss(string)
* **dataEmissao:** data de emissão do documento de saídano formato dd-mm-aaaa hh:mi:ss(string)
* **numeroDocumento:** número do documento associado com a saida(string)
* **valorTotal:** valor total da saida(decimal)
* **mercadorias:** lista de itens disponíveis da saida, cada um contendo:
	* **idProduto:** id do produto (long)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotal:** valor total do item (decimal)
* **servicos:** lista de serviços prestados com a saida, cada um contendo:
	* **idServico:** id do produto (long)
	* **unidade:** unidade utilizada na venda (string)
	* **quantidade:** quantidade vendida do produto na unidade informada (decimal)
	* **valorTotal:** valor total do item (decimal)
### Exemplo

GET https://www.vpsa.com.br/apps/api/saidas?entidades=1

<pre>
[
   {
      "id":1,
      "dataAlteracao":"01-01-2013",
      "cancelado":false,
      "tipoSaida": "VENDA_PRODUTOS",
      "dataSaida":"01-01-2013 00:00:00",
      "dataEmissao":"01-01-2013 00:00:00",
      "idTerceiro":105
      "idEntidade":2,
      "numeroDocumento":”124578”,
      "valorTotal":500.00,
      "mercadorias":
       [
         {
			     "idProduto":7,
			     "unidade":"UN",
			     "quantidade":1.00,
                             "valorTotal":250.00
         }
       ],
      "servicos":
       [
         {
			     "idServico":8,
			     "unidade":"MES",
			     "quantidade":3.00,
                             "valorTotal":250.00
         }
       ]
   }
]
</pre>