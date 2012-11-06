Acompanhe este Roadmap e prepare-se para as atualizações da API. As datas definidas aqui são apenas previsões da disponibilização em produção e podem ser alteradas. Geralmente, as alterações são efetuadas nas terças e quintas-feiras à noite.

### 08/11/2012

Novas APIs:
 * GET contas-disponibilidade
 * POST baixas
 * GET lancamentos-padroes
 * POST provisoes
 * GET categorias-produtos
 * GET categorias-servicos

Alterações em APIs:
 * GET produtos:
  * Adição do parâmetro categoria (id da categoria), possibilitando filtrar produtos por categoria.
  * Inclusão dos campos "especificacao", "descontoMaximo", "comissao" e "margemLucro".
 * GET servicos:
  * Adição do parâmetro categoria (id da categoria), possibilitando filtrar serviços por categoria.
 * POST pedidos:
  * Inclusão do atributo "observacao".
 * GET contas-pagar:
  * Unificação de contas a pagar e contas pagas.
  * Inclusão dos campos "baixada", "numeroDocumento" e "tipoDocumento".
 * GET contas-receber:
  * Unificação de contas a receber e contas recebidas.
  * Inclusão do campo "baixada", "numeroDocumento" e "tipoDocumento".

APIs removidas:
 * GET contas-pagas ("contas pagas" estão dentro da API de "contas a pagar", com atributo baixada = true)
 * GET contas-recebidas ("contas recebidas" estão dentro da API de "contas a receber", com atributo baixada = true)

Atualizações:

* Permitir troca de usuário na tela de permissão.

### Sem previsão

Atualizações:

* Adequação à especificação do OAuth 2.0: aceitar client_id e client_secret.

Novas APIs:
  * Plano Gerencial
  * Demonstrativo Contábil
  * Demonstrativo Financeiro
  * Adiantamentos pagos (Listagem e criação)
  * Adiantamentos recebidos (Listagem e criação)