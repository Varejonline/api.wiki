API para consulta de apurações de comissão. Somente são retornados registros gerados com tipo de apuração: por vendedor.

### URLs

GET https://integrador.varejonline.com.br/apps/api/comissao

### Parâmetros

* **desde:** Data de início considerado na filtragem das vendas associadas à apuração, [veja o filtro de datas] (Filtro-de-Datas) [Obrigatório]
* **ate:** Data de fim considerado na filtragem das vendas associadas à apuração, [veja o filtro de datas] (Filtro-de-Datas) [Obrigatório]
* **representantes:** Lista de representantes que realizaram as vendas associadas à apuração [veja como funciona este filtro] (Filtro-de-Representantes)
* **entidades:** Lista de entidades onde foram realizadas as vendas associadas à apuração [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **representanteId** id do representante associado à comissão (long).
* **entidadeId** id da entidade onde a comissão foi gerada (long).
* **numeroComissao** número da apuração da comissão (string).
* **dataComissao** data em que a apuração foi realizada, no formato dd-mm-aaaa (string).
* **valorComissao** valor da comissão calculada (BigDecimal).
* **dataVencimento** data do primeiro vencimento para pagamento da comissão ao representante, no formato dd-mm-aaaa (string).
* **itens:** itens de venda considerados no cálculo da comissão
 * **idProduto:** id do produto/serviço vendido considerado na apuração da comissão (long)
 * **idPedido:** id do pedido de venda onde está o item vendido (long)
 * **dataPedido** data do pedido de venda onde está o item vendido, no formato dd-mm-aaaa (string)
 * **valorUnitario:** valor unitário do produto/serviço vendido (BigDecimal)
 * **porcentagemComissao:** percentual de comissão aplicado sobre o valor líquido do item na venda (decimal)
 * **valorRealizado:** valor da comissão realizada (pendente de pagamento ao representante) (decimal)
 * **valorFaturado:** valor da comissão faturado (decimal)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/comissao?desde=01/03/2015&ate=31/03/2015

<pre>
[
   {
      "dataVencimento":"10-03-2015",
      "itens":[
         {
            "idProduto":3219,
            "valorUnitario":83.2000,
            "porcentagemComissao":20,
            "valorFaturado":85.280000,
            "valorRealizado":0,
            "idPedido":2577,
            "dataPedido":"10-03-2015",
         }
      ],
      "entidadeId":16,
      "numeroComissao":"00042-15",
      "valorComissao":17.06,
      "dataComissao":"25-03-2015",
      "representanteId":13
   }
]
</pre>