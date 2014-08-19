# Documentação das API´s de Integração VPSA
### Integrando com o VPSA

* Crie sua conta no [DevCenter](https://www.vpsa.com.br/store/devcenter/aplicativos) e cadastre seu aplicativo.
* Integre seu aplicativo [via OAuth 2.0](wiki/Fluxo-de-autoriza%C3%A7%C3%A3o-via-OAuth-2.0)
* Acesse os dados do usuário através das APIs abaixo.
* Como [simular uma requisição] (wiki/COMO-ENVIAR-UMA-REQUISIÇÃO-DIRETAMENTE-PARA-A-API-DO-VPSA) para a API do VPSA pelo Firefox.

### API's
* Administrativas
 * [GET dados-login](wiki/GET-dados-login)
 * [GET empresas](wiki/GET empresas)
 * [GET entidades](wiki/GET entidades)
 * [GET terceiros](wiki/GET terceiros)
 * [POST terceiros](wiki/POST terceiros)
 * [PUT terceiros](wiki/PUT terceiros)
* Compras
 * [GET pedidos-compra](wiki/GET-pedidos-compra)
 * [POST pedidos-compra](wiki/POST-pedidos-compra)
 * [PUT pedidos-compra](wiki/PUT-pedidos-compra)
 * [GET plano-pagamento](wiki/GET-planos-pagamento-compras)
 * [POST plano-pagamento](wiki/POST-planos-pagamento-compras)
 * [PUT plano-pagamento](wiki/PUT-planos-pagamento-compras)
* Financeiras
 * [GET adiantamentos-pagos](wiki/GET-adiantamentos-pagos)
 * [POST adiantamentos-pagos](wiki/POST-adiantamentos-pagos)
 * [GET adiantamentos-recebidos](wiki/GET-adiantamentos-recebidos)
 * [POST adiantamentos-recebidos](wiki/POST-adiantamentos-recebidos)
 * [POST baixas](wiki/POST-baixas)
 * [GET boletos](wiki/GET-boletos)
 * [POST boletos](wiki/POST-boletos)
 * [GET Impressao boletos](wiki/GET-impressao)
 * [GET contas-disponibilidade](wiki/GET contas-disponibilidade)
 * [GET contas-pagar](wiki/GET contas-pagar)
 * [GET contas-receber](wiki/GET contas-receber)
 * [GET lancamentos-padroes](wiki/GET lancamentos-padroes)
 * [GET negociacoes-cartao](wiki/GET-negociacoes-cartao)
 * [GET planos-gerenciais](wiki/GET planos-gerenciais)
 * [GET planos-gerenciais/:id/demonstrativo-contabil](wiki/GET demonstrativo-contabil)
 * [GET planos-gerenciais/:id/demonstrativo-financeiro](wiki/GET demonstrativo-financeiro)
 * [GET previsoes](wiki/GET-previsoes)
 * [POST provisoes](wiki/POST-provisoes)
* Fiscais
 * [GET classificacoes-fiscais-produtos](wiki/GET-classificacoes-fiscais-produtos)
 * [GET conhecimentos-transporte](wiki/GET-conhecimentos-transporte)
 * [GET cupons-fiscais-emitidos](wiki/GET-cupons-fiscais-emitidos)
 * [GET notas-consumo](wiki/GET-notas-consumo)
 * [GET notas-mercadoria](wiki/GET-notas-mercadoria)
 * [GET notas-servico](wiki/GET-notas-servico)
 * [GET reducoes-z](wiki/GET-reducoes-z)
* Operacionais
 * [GET balancos-estoque](wiki/GET balancos-estoque)
 * [POST balancos-estoque](wiki/POST balancos-estoque)
 * [GET classificacoes-clientes](wiki/GET classificacoes-clientes)
 * [GET categorias-produto](wiki/GET categorias-produto)
 * [POST categorias-produto](wiki/POST categorias-produto)
 * [PUT categorias-produto](wiki/PUT categorias-produto)
 * [GET categorias-servico](wiki/GET categorias-servico)
 * [POST categorias-servico](wiki/POST categorias-servico)
 * [PUT categorias-servico](wiki/PUT categorias-servico)
 * [GET devolucoes](wiki/GET devolucoes)
 * [GET entradas](wiki/GET entradas)
 * [GET grades](wiki/GET-grades)
 * [POST grades](wiki/POST-grades)
 * [GET Niveis Categoria](wiki/GET niveis-categoria)
 * [GET Orcamentos](wiki/GET Orcamentos)
 * [POST Orcamentos](wiki/POST Orcamentos)
 * [GET pedidos](wiki/GET pedidos)
 * [POST pedidos](wiki/POST pedidos)
 * [POST pedidos/:id/cancelar](wiki/POST-pedidos-cancelar)
 * [GET planos-pagamento](wiki/GET planos-pagamento)
 * [GET produtos](wiki/GET produtos)
 * [POST produtos](wiki/POST produtos)
 * [PUT produtos](wiki/PUT produtos)
 * [GET representantes](wiki/GET representantes)
 * [GET saidas](wiki/GET saidas)
 * [GET saldos-mercadorias](wiki/GET saldos-mercadorias)
 * [GET servicos](wiki/GET servicos)
 * [POST Tabela de Preços] (POST Tabela de Preços)
 * [GET tabelas-preco](wiki/GET-tabelas-preco)
 * [GET tabelas-preco/:id/produtos](wiki/GET-tabelas-preco-produtos)
 * [PUT tabelas-preco/:id/produtos](wiki/PUT-tabelas-preco-produtos)
 * [GET tabelas-preco/:id/servicos](wiki/GET-tabelas-preco-servicos)
 * [PUT tabelas-preco/:id/servicos](wiki/PUT-tabelas-preco-servicos)
 * [GET unidades](wiki/GET-unidades)
 * [POST unidades](wiki/POST-unidades)
 * [PUT unidades](wiki/PUT-unidades)
* Filtros
 * [Paginação] (wiki/Paginação de resultados)
 * [Datas] (wiki/Filtro-de-Datas)
 * [Entidades] (wiki/Filtro-de-Entidades)

### Atualizações

* [Change Log] (wiki/Change Log)
* [Roadmap] (wiki/Roadmap)

### Ferramentas da comunidade

* [Gem para integração Ruby on Rails](https://github.com/jpjcjbr/omniauth-vpsa)