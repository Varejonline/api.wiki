Veja abaixo as últimas alteração da API:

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

# 26/07/2017
## [GET Saldos Mercadorias](https://github.com/Varejonline/api/wiki/GET-saldos-mercadorias)
* Inclusão dos dados da mercadoria associada ao item

## [GET Entradas](https://github.com/Varejonline/api/wiki/GET-Entradas)
* Inclusão da Provisão a pagar associada a entrada.

## [GET Saídas](https://github.com/Varejonline/api/wiki/GET-saidas)
* Inclusão da Provisão a receber associada a entrada.
* Inclusão dos dados da mercadoria associada ao item

# 11/07/2017
## [POST Renegociação Pagar](https://github.com/Varejonline/api/wiki/Renegociação-Contas-Pagar)
* Inclusão do controle de juros e multa durante uma renegociação.

## [POST Renegociação Receber](https://github.com/Varejonline/api/wiki/Renegociação-Contas-Receber)
* Inclusão do controle de juros e multa durante uma renegociação.

## [Get Contas Receber](https://github.com/Varejonline/api/wiki/GET-Contas-receber)
* Pesquisa de Parcelas por documento do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) associado

## [Get Contas Pagar](https://github.com/Varejonline/api/wiki/GET-Contas-pagar)
* Pesquisa de Parcelas por documento do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) associado

# 23/06/2017
## [GET Produtos](https://github.com/Varejonline/api/wiki/GET-Produtos)
* Inclusão do filtro somenteAtivos para filtrar somente produto ativos no retorno da endpoint

# 08/05/2017

## [GET Terceiros](https://github.com/Varejonline/api/wiki/GET-Terceiros)
* Inclusão do atributo que indica o id da entidade onde ocorreu o cadastro do terceiro

# 05/04/2017

## [GET lancamentos-contabeis](https://github.com/Varejonline/api/wiki/GET-Lançamentos-Contábeis)
* Novo endpoint de coleta de lançamentos contábeis.

# 04/04/2017

## [DELETE Provisão](https://github.com/Varejonline/api/wiki/DELETE-Provisão)
* Novo endpoint de exclusão de provisões a receber e pagar.

## [POST renegociacao-pagar](https://github.com/Varejonline/api/wiki/Renegociação-Contas-Pagar)
* Novo endpoint para geração de renegociação de contas a pagar.

## [POST provisoes](/Varejonline/api/wiki/POST-provisoes)
* Possibilidade de informar as parcelas customizadas.

## [GET contas-pagar](/Varejonline/api/wiki/GET-contas-pagar)
* Possibilidade de filtrar parcelas pelo id da provisão
* incluído o id da provisão no retorno do endpoint

## [GET contas-receber](/Varejonline/api/wiki/GET-contas-receber)
* Possibilidade de filtrar parcelas pelo id da provisão
* incluído o id da provisão no retorno do endpoint