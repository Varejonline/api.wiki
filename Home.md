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
 * [GET entidades](wiki/GET entidades)
 * [GET terceiros](wiki/GET terceiros)
 * [POST terceiros](wiki/POST terceiros)
* Financeiras
 * [GET contas-pagar](wiki/GET contas-pagar)
 * [GET contas-pagas](wiki/GET contas-pagas)
 * [GET contas-receber](wiki/GET contas-receber)
 * [GET contas-recebidas](wiki/GET contas-recebidas)
* Operacionais
 * [GET classificacoes-clientes](wiki/GET classificacoes-clientes)
 * [GET pedidos](wiki/GET pedidos)
 * [POST pedidos](wiki/POST pedidos)
 * [GET planos-pagamento](wiki/GET planos-pagamento)
 * [GET produtos](wiki/GET produtos)
 * [GET representantes](wiki/GET representantes)
 * [GET saldos-mercadorias](wiki/GET saldos-mercadorias)
 * [GET servicos](wiki/GET servicos)

### Regras gerais

* [Paginação de resultados] (wiki/Paginação de resultados)
* [Filtro de datas] (wiki/Filtro-de-Datas)
* [Filtro de entidades] (wiki/Filtro-de-Entidades)