# Documentação das API´s de Integração VPSA

### Para integrar seu aplicativo:

1. Crie sua conta no [DevCenter da VPSA](https://www.vpsa.com.br/store/devcenter/aplicativos) e cadastre seu aplicativo.

2. Prepare seu aplicativo para [pedir acesso](wiki/Fluxo-de-autoriza%C3%A7%C3%A3o-via-OAuth-2.0) aos dados do usuário.

3. Integre seu aplicativo usando as APIs listadas abaixo.

### Iniciando uma integração

* [Autorização via OAuth 2.0](wiki/Fluxo-de-autoriza%C3%A7%C3%A3o-via-OAuth-2.0)
* [Integrando um aplicativo Ruby on Rails](https://github.com/jpjcjbr/omniauth-vpsa)

### API's
* Administrativas
 * [GET entidades](GET entidades)
 * [GET terceiros](GET terceiros)
 * [POST terceiros](POST terceiros)
* Financeiras
 * [GET contas-pagar](GET contas-pagar)
 * [GET contas-pagas](GET contas-pagas)
 * [GET contas-receber](GET contas-receber)
 * [GET contas-recebidas](GET contas-recebidas)
* Operacionais
 * [GET classificacoes-clientes](GET classificacoes-clientes)
 * [GET pedidos](GET pedidos)
 * [POST pedidos](POST pedidos)
 * [GET planos-pagamento](GET planos-pagamento)
 * [GET produtos](GET produtos)
 * [GET representantes](GET representantes)
 * [GET saldos-mercadorias](GET saldos-mercadorias)
 * [GET servicos](GET servicos)

### Regras gerais

* [Paginação de resultados] (wiki/Paginação de resultados)
* [Filtro de datas] (wiki/Filtro-de-Datas)
* [Filtro de entidades] (wiki/Filtro-de-Entidades)