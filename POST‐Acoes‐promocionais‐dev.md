
> POST https://integrador.varejonline.com.br/apps/api/acoes-promocionais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **nome:** (String) _(obrigatório)_
* **localizador:** (String) _(obrigatório)_
* **objetivo:** [objetivo](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-objetivos) da ação promocional (String) _(obrigatório)_
* **vigenciaInicial:** (string dd-MM-yyyy) _(obrigatório)_
* **vigenciaFinal:**  (string dd-MM-yyyy) _(obrigatório)_
* **considerarTodoEstoque:**  (boolean) _(opcional, padrão: false)_
* **entidades:**  (Lista de objetos complexos) _(obrigatório)_
  * **id:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (Long) _(obrigatório)_
* **ativa :** (boolean)  _(opcional, padrão: true)_
* **motivoDesconto:** (string) _(opcional)_
* **franquias:**  (Lista de objetos complexos) _(opcional)_
  *   **id:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) _(opcional)_
  *   **documento:** documento do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) com/sem formatação _(opcional)_
* **regra:** (objeto complexo) _(obrigatório)_
  * **modalidade:** QUANTIDADE, VALOR ou COMBINACAO (String) _(obrigatório)_
  * **restricao:** _(obrigatório)_
    * **documentoObrigatorio:** _(opcional, padrão: false)_
    * **somentePagamentoDinheiro:** _(opcional, padrão: false)_
    * **usoUnicoCliente:** possível true somente se documentoObrigatorio = true _(opcional, padrão: false)_
    * **utilizarAtivador:** _(opcional, padrão: false)_
    * **permiteAcumuloComOutrasAcoes:** _(opcional, padrão: false)_
  * **As propriedades faixaFixa e faixas são mutualmente exclusivas. Obrigatórias para modalidades QUANTIDADE e VALOR. Não podem ser informadas quando COMBINACAO.** 
  * **faixaFixa:** objeto complexo
      * **valorBase:** (decimal)
      * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio)
      * **ativador:** deve conter uma lista de produtos ou uma lista de categorias _(obrigatório se utilizarAtivador = true)_
        * **produto:** [produto](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
          * **id:**
          * **codigoSistema:**
          * **codigoInterno:**
          * **codigoBarras:**
        * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long))
  * **faixas:** Lista de objetos complexos
    * **valorInicial:** (decimal)
    * **valorFinal:** (decimal)
    * **tipo:** MENOR_IGUAL_QUE, DE_ATE, MAIOR_IGUAL_QUE;
    * **ativador:** [ativador](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-ativador) _(obrigatório se utilizarAtivador = true)_
    * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio)
* **item:** objeto complexo
  * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para cada produto)_
    * **id:**
    * **codigoSistema:**
    * **codigoInterno:**
    * **codigoBarras:** 
  * **estruturaCategorias:** Lista de uma lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(List(Long)))
* **combinacoes:** 
  * **combinacaoProdutos:** Lista de objetos complexos
    * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para cada produto)_
      * **id:**
      * **codigoSistema:**
      * **codigoInterno:**
      * **codigoBarras:** 
    * **quantidade:** (decimal)
  * **combinacaoEstruturas:** Lista de objetos complexos
    * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long))
    * **quantidade:** (decimal)
  * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio)


