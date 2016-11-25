Veja abaixo as últimas alteração da API:

# 25/11/2016

## [GET saídas](/Varejonline/api/wiki/GET saidas)
* Inclusão de novos atributos para exibição dos impostos da saída.
* Controle de id para itens de venda (utilizado para vínculo com itens devolvidos no endpoint de devolução de venda)

## [GET devolucoes](/Varejonline/api/wiki/GET devolucoes)
* Inclusão do id do item devolvido na saída de origem.

# 03/10/2016

## [GET devoluções](/Varejonline/api/wiki/GET-devolucoes)
* **tipoDevolucao:** Novo atributo que define se a devolução foi realizada no PDV (OFFLINE) ou no ERP (ONLINE)

# 21/09/2015

## [GET planos pagamento](/Varejonline/api/wiki/GET%20planos%20pagamento)
* **documentoTerceiro:** Novo filtro de busca de plano de pagamento por CNPJ de cliente. 

## [GET orcamentos](/Varejonline/api/wiki/GET%20orcamentos)
* **numeroPedidoCliente:** Novo filtro de busca por número do pedido que originou o orçamento (Pedido de compra em software terceiro gerando orçamento de venda no ERP Varejonline)
* **numeroPedidoCliente:** Novo atributo com o número do pedido que originou o orçamento (string)
* **documentoTerceiro:** Novo atributo com o documento do cliente associado ao orçamento (string)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do orçamento.

## [POST orcamentos](/Varejonline/api/wiki/POST%20orcamentos)
* **numeroPedidoCliente:** Novo atributo com o número do pedido que originou o orçamento (string)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do orçamento.

## [PUT orcamentos](/Varejonline/api/wiki/PUT%20orcamentos)
* **numeroPedidoCliente:** Novo atributo com o número do pedido que originou o orçamento (string)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do orçamento.

## [GET Pedidos Compra](/Varejonline/api/wiki/GET-pedidos-compra)
* **cnpjFornecedor:** documento do terceiro fornecedor do pedido de compra (string)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do pedido.

## [POST Pedidos Compra](/Varejonline/api/wiki/POST-pedidos-compra)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do pedido.

## [PUT Pedidos Compra](/Varejonline/api/wiki/PUT-pedidos-compra)
* **produto:** Novo atributo agrupando os dados do produto na relação de itens do pedido.