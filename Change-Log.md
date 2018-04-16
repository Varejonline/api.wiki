Veja abaixo as últimas alteração da API:

# 16/04/2018
## [GET tabelas-preco](/Varejonline/api/wiki/GET-tabelas-preco)
Inclusão de atributos:

* **ativo:** indica se a tabela pode (true) ou não (false) ser aplicada (boolean).

* **excluido:** indica se a tabela foi (true) ou não (false) excluída no sistema (boolean).

* **inicioVigencia:** data inicial na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).

* **fimVigencia:** data final na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).



# 28/03/2018
## [GET Notas Mercadoria](https://github.com/Varejonline/api/wiki/GET-notas-mercadoria)
* Inclusão do filtro tipo
* Inclusão do detalhamento dos produtos da saída.
* Inclusão da filtragem por entidade

# 27/03/2018
## [GET, POST e PUT Terceiros](https://github.com/Varejonline/api/wiki/GET-Terceiros)
* Inclusão do tipo do telefone

## [GET Pedido](https://github.com/Varejonline/api/wiki/GET-pedidos)
* Inclusão do detalhamento do desconto dos itens (Desconto no item ou no total da venda)

## [GET Saídas](https://github.com/Varejonline/api/wiki/GET-saidas)
* Inclusão do detalhamento do desconto dos itens (Desconto no item ou no total da venda)

# 06/03/2018
## [GET, POST e PUT Produtos](https://github.com/Varejonline/api/wiki/GET-Produtos)
* Inclusão do atributo custoUnitarioRoyalties - define o valor unitário cobrado em royalties da mercadoria.

## [GET, POST e PUT Serviços](https://github.com/Varejonline/api/wiki/GET-servicos)
* Novas APIs de POST e PUT de serviços e inúmeros atributos novos no GET.

# 20/02/2018
## [GET custo-produtos](https://github.com/Varejonline/api/wiki/GET-Custo-Produtos)
* Inclusão da API

# 10/01/2018
## [GET, POST e PUT Produto](https://github.com/Varejonline/api/wiki/Endpoints-Produtos)
* Inclusão dos atributos de unidades proporcionais e do controle de estoque mínimo e máximo por SKU e por Loja.

# 21/12/2017
## [GET Orçamentos](https://github.com/Varejonline/api/wiki/GET-Orcamentos)
* Inclusão do controle de Status e do Id da Saída que efetivou a venda do orçamento (Quanto aplicável).

# 20/12/2017
## [POST XML Entrada](https://github.com/Varejonline/api/wiki/POST-XML-Entrada)
* Inclusão da Documentação para POST de XML de Entrada

# 04/12/2017
## [GET Saídas](https://github.com/Varejonline/api/wiki/GET-saidas)
* Novo Atributo **idEntradaDevolvida** que é o id da [entrada](https://github.com/Varejonline/api/wiki/GET-entradas) original que está sendo devolvida quando **tipoSaida** for "DEVOLUCAO_COMPRA"

# 19/10/2017
## [GET Notas Mercadorias](https://github.com/Varejonline/api/wiki/GET-notas-mercadoria)
* Novo Atributo: Chave do documento fiscal

# 05/10/2017
## [GET Contas Contábeis](https://github.com/Varejonline/api/wiki/GET-Contas-Contábeis)
* Novo endpoint para coleta de contas contábeis

## [POST Lançamentos Contábeis](https://github.com/Varejonline/api/wiki/POST-Lançamentos-Contábeis)
* Novo endpoint para criação de Lançamentos Contábeis

## [GET Lançamentos Contábeis](https://github.com/Varejonline/api/wiki/GET-Lançamentos-Contábeis)
* Novos Atributos nas contas contábeis do lançamento (Id e Nome)