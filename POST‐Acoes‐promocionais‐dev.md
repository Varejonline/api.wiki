
> POST https://integrador.varejonline.com.br/apps/api/acoes-promocionais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **descricao:** (String) _(obrigatório)_
* **localizador:** (String) _(obrigatório)_
* **objetivo:** [objetivo](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-objetivos) da ação promocional (String) _(obrigatório)_
* **vigenciaInicial:** (string dd-MM-yyyy) _(obrigatório)_
* **vigenciaFinal:**  (string dd-MM-yyyy) _(obrigatório)_
* **considerarTodoEstoque:**  (boolean) _(opcional, padrão: false)_
* **entidades:**  Lista de objetos complexos das entidades que farão parte da ação _(obrigatório)_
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
  * _As propriedades faixaFixa e faixas são mutuamente exclusivas. Uma delas é obrigatória para modalidades QUANTIDADE e VALOR e não podem ser informadas quando COMBINACAO_ 
  * **faixaFixa:** objeto complexo
      * **valorBase:** (decimal)
      * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio)
      * **ativador:** [ativador](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-ativador) _(obrigatório se utilizarAtivador = true)_
  * **faixas:** Lista de objetos complexos
    * **valorInicial:** (decimal) _(obrigatório)_
    * **valorFinal:** (decimal) _(obrigatório)_
    * **tipo:** MENOR_IGUAL_QUE, DE_ATE ou MAIOR_IGUAL_QUE _(obrigatório)_
    * **ativador:** [ativador](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-ativador) _(obrigatório se utilizarAtivador = true)_
    * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio) _(obrigatório)_
* **item:** objeto complexo. Deve conter uma estrutura de categorias ou uma lista de produtos que irão ativar a ação promocional _(Obrigatório e usado somente quando a modalidade é QUANTIDADE ou VALOR). As propriedades produtos e estruturaCategorias são mutuamente exclusivas_  
  * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para cada produto)_
    * **id:**
    * **codigoSistema:**
    * **codigoInterno:**
    * **codigoBarras:** 
  * **estruturaCategorias:** Lista de uma lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto). Uma categoria não pode ser repetida em uma lista. Cada lista deve ser única. (List(List(Long)))
* **combinacoes:** objeto complexo. Deve conter uma lista de combinação de estruturas ou uma lista de combinação de produtos que irão ativar a ação promocional e os prêmios de cada combinação _(Obrigatório e usado somente quando a modalidade é COMBINACAO). As propriedades combinacaoProdutos e combinacaoEstruturas são mutuamente exclusivas_
  * **combinacaoProdutos:** Lista de objetos complexos
    * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para cada produto)_
      * **id:**
      * **codigoSistema:**
      * **codigoInterno:**
      * **codigoBarras:** 
    * **quantidade:** (decimal) _(obrigatório)_
  * **combinacaoEstruturas:** Lista de objetos complexos
    * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long)) _(obrigatório)_
    * **quantidade:** (decimal) _(obrigatório)_
  * **premios:** Lista de [prêmios](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-pr%C3%AAmio) _(obrigatório)_


### [Clique aqui para ver Exemplos](https://github.com/Varejonline/api/wiki/GET-A%C3%A7%C3%B5es-promocionais-dev/_edit#exemplo-1)