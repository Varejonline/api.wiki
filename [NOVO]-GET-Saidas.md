### URLs

GET https://www.vpsa.com.br/apps/api/saidas

GET https://www.vpsa.com.br/apps/api/saidas/:id

### Parâmetros

* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)

### Retorno
    
* **id:** identificador da saida (long)
* **dataAlteracao:** última data de alteração da saída, no formato dd-mm-aaaa (string)
* **cancelado:** informa se a saída está cancelada (boolean)
* **idEntidade:** identificador da entidade onde ocorreu a saída (long)
* **idTerceiro:** id to terceiro utilizado (long)
* **tipoSaida:** identificador do tipo da saída: PEDIDO_VENDA, SAIDA_DIVERSA, ENTRADA_PRODUTOS, ENTRADA_DIVERSA, DEVOLUCAO_VENDA, SALDO_INICIAL, PRODUTO_COMPOSTO, BAIXA_COMPONENTES, ATENDIMENTO_REQUISICAO, TRANSFERENCIA, DEVOLUCAO_COMPRA, AJUSTE_ESTOQUE, SAIDA_PRODUTOS ou NOTA_SUBSTITUTIVA.
* **data:** data em que a saída foi efetuada, no formato dd-mm-aaaa (string)
* **dataEmissao:** data em que a saída foi emitida, no formato dd-mm-aaaa (string)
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

GET https://www.vpsa.com.br/apps/api/saidas?entidades=1

<pre>
[
   {
        "id": 8,
        "data": "04-04-2013",       
        "mercadorias": [
            {
                "quantidade": 1,
                "valorTotal": 108,
                "unidade": "PC",
                "idProduto": 41
            },
            {
                "quantidade": 1,
                "valorTotal": 129,
                "unidade": "JG",
                "idProduto": 40
            }
        ],
        "servicos": [],
        "valorTotal": 237,
        "numeroDocumento": "0003-0000042",
        "idEntidade": 7,
        "dataEmissao": "04-04-2013",
        "cancelado": false,
        "dataAlteracao": "04-04-2013",
        "idTerceiro": 1,
        "tipoSaida": "NOTA_SUBSTITUTIVA"       
   },   
   {
        "id": 436,
        "data": "09-04-2013",
        "mercadorias": [
            {
                "quantidade": 1,
                "valorTotal": 33,
                "unidade": "PC",
                "idProduto": 886
            },
            {
                "quantidade": 1,
                "valorTotal": 228,
                "unidade": "PC",
                "idProduto": 885
            }
        ],
        "servicos": [
            {
                "quantidade": 2,
                "valorTotal": 574,
                "unidade": "Mão de Obra",
                "idServico": 17
            }
        ],
        "valorTotal": 261,
        "numeroDocumento": "0007-0000038",
        "idEntidade": 8,
        "dataEmissao": "09-04-2013",
        "cancelado": false,
        "dataAlteracao": "12-04-2013",
        "idTerceiro": 1,
        "tipoSaida": "NOTA_SUBSTITUTIVA"
   }                                              
]
</pre>