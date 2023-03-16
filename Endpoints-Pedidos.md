## [GET pedidos](/Varejonline/api/wiki/GET-pedidos)
## [POST pedido](/Varejonline/api/wiki/POST-pedidos)
## [POST cancelar](/Varejonline/api/wiki/POST-pedidos-cancelar)
## [POST alterar-status](/Varejonline/api/wiki/POST-pedidos-alterar-status)
## [POST ajustar-data-entrega](/Varejonline/api/wiki/POST-pedidos-ajustar-data-de-entrega)
## [POST adicionar-observacao-entrega](/Varejonline/api/wiki/POST-pedidos-adicionar-observacao-entrega)
## [POST atribuir-url-etiqueta](/Varejonline/api/wiki/POST-pedidos-atribuir-url-etiqueta)

### Integração de pedidos de ecommerce

Caro parceiro, para realizar a integração de pedidos de ecom, algumas recomendações são indicadas. Separamos esse tópico para auxiliar na orientação desses itens.

**Ponto 1:** Para facilitar o rastreio do usuário e o controle na integração, sugerimos a utilização do atributo **numeroPedidoCliente**, onde o integrador deve informar o nr do pedido no ecommerce. Com isso, facilmente o usuário consegue encontrar o pedido no sistema e a integração, antes de tentar uma retransmissão de pedido por falha de comunicação, pode consultar no [GET Pedidos](https://github.com/Varejonline/api/wiki/GET-pedidos) se o pedido com o respectivo já existe ou não no sistema.

**Ponto 2:** Para facilitar os controles operacionais sobre os fluxos de Picking e Packing dos pedidos, orientamos que sejam informados os valores apropriados nos campos **origem**, **intermediador** e **tipo**. Com isso o operador saberá se o cliente irá retirar o produto em loja ou se o produto deve ser despachado via entregador, saberá também a origem do pedido para clientes com múltiplas origens de venda online.

**Ponto 3:** Se o fluxo do seu cliente prevê esse recurso, é possível solicitar ao sistema a emissão automática da nota assim que o pedido é integrado, para isso, basta informar no atributo **emitirNotaFiscal** o valor true. Se todas as informações necessárias estiverem devidamente informadas, a nota será emitida. Com isso será eliminado um processo manual do cliente. Caso o pedido sejá um presente, ainda é possível marcar o atributo **emitirNotaFiscalPresente** como true, permitindo que uma nota simplifica seja automaticamente emitida para que seja entregue ao destinatário.

**Ponto 4:** Informe o endereço de entrega da mercadoria (Atributo **enderecoEntrega**), quando aplicável. Muitas vezes o recebedor não é o mesmo que o comprador de um pedido.

**Ponto 5:** É possível importar para dentro do sistema a URL contendo a etiqueta de transporte da mercadoria. Muitos sistema de TMS publicam um link para geração da etiqueta de transporte. Informe a url no atributo **urlEtiqueta** ou por meio de um [POST Adicional](https://github.com/Varejonline/api/wiki/POST-pedidos-atribuir-url-etiqueta) posterior a entrada do pedido no sistema.






