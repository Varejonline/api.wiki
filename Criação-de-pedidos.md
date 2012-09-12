###Endereços 
POST https://www.vpsa.com.br/apps/api/pedidos/

###Parâmetros
Para a criação de um pedido, deve-se realizar uma requisição POST contendo informações do pedido e de seu(s) item(ns):
* **data:** data de criação do pedido (string)
* **idEntidade:** id da entidade utlizada (long)
* **idPlanoPagamento:** id do plano de pagamento utilizado (long)
* **idRepresentante:** id to representante utilizado (long)
* **idTerceiro:** id to terceiro utilizado (long)
* **valorFrete:** valor de frete do pedido (decimal)
* **valorOutros:** valor de outros do pedido (decimal)
* **valorSeguro:** valor de seguro do pedido (decimal)
* **itens[0].idItem:** id do produto (long)
* **itens[0].qte:** quantidade do item (long)
* **itens[0].valorDesconto:** valor de desconto do item (decimal)
* **itens[0].valorUnitario:** valor unitário do item (decimal)


A lista de itens de um pedido deve ser informada com índices, exemplo:
* Lista de itens
	* Primeiro item
		* itens[0].idItem: 1
		* itens[0].qte: 100
		* itens[0].valorDesconto: 0
		* itens[0].valorUnitario: 10
	* Segundo item
		* itens[1].idItem: 2
		* itens[1].qte: 5
		* itens[1].valorDesconto: 5
		* itens[1].valorUnitario: 10

###Retorno
Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do pedido gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST

### Exemplo de uso 
POST https://www.vpsa.com.br/apps/api/pedidos