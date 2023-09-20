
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
  * **faixaFixa:** objeto complexo
      * **valorBase:** (decimal)
      * **premios:** Lista de objetos complexos. Cada prêmio pode possuir nenhuma ou apenas uma das propriedades: categoriasProduto, produtos, combinacao. 
        * **tipoPremio:** [tipo de prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-tipos-pr%C3%AAmio) _(obrigatório)_ (String)
        * **tipoConfiguracao:** [tipo de configuração do prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-configura%C3%A7%C3%A3o-tipo-pr%C3%AAmio) _(obrigatório)_ (String)
        * **tipoDesconto:** PERCENTUAL, VALOR (String) _(obrigatório de acordo com o tipoPremio)_
        * **desconto:** (decimal) _(obrigatório se tipoDesconto.VALOR)_
        * **categoriasCliente:** (List<Long>)) _(Opcional)_
        * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long)) 
        * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
          * **id:**
          * **codigoSistema:**
          * **codigoInterno:**
          * **codigoBarras:** 
        * **combinacao:** 
          * **combinacoesProdutos:** Lista de objetos complexos
            * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
              * **id:**
              * **codigoSistema:**
              * **codigoInterno:**
               * **codigoBarras:**
             * **quantidade:** (decimal) _(obrigatório)_
      * **ativador:** deve conter uma lista de produtos ou uma lista de categorias _(obrigatório se utilizarAtivador = true)_
        * **produto:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
          * **id:**
          * **codigoSistema:**
          * **codigoInterno:**
          * **codigoBarras:**
        * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long))
  * **faixas:** Lista de objetos complexos
    * **valorInicial:** (decimal)
    * **valorFinal:** (decimal)
    * **tipo:** MENOR_IGUAL_QUE, DE_ATE, MAIOR_IGUAL_QUE;
    * **premios:**
    * **ativador:** deve conter uma lista de produtos ou uma lista de categorias _(obrigatório se utilizarAtivador = true)_
      * **produto:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
        * **id:**
        * **codigoSistema:**
        * **codigoInterno:**
        * **codigoBarras:**
      * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long))
    * **premios:** Lista de objetos complexos. Cada prêmio pode possuir nenhuma ou apenas uma das propriedades: categoriasProduto, produtos, combinacao. 
        * **tipoPremio:** [tipo de prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-tipos-pr%C3%AAmio) _(obrigatório)_ (String)
        * **tipoConfiguracao:** [tipo de configuração do prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-configura%C3%A7%C3%A3o-tipo-pr%C3%AAmio) _(obrigatório)_ (String)
        * **tipoDesconto:** PERCENTUAL, VALOR (String) _(obrigatório de acordo com o tipoPremio)_
        * **desconto:** (decimal) _(obrigatório se tipoDesconto.VALOR)_
        * **categoriasCliente:** (List<Long>)) _(Opcional)_
        * **categoriasProduto:** Lista de ids de [categorias](https://github.com/Varejonline/api/wiki/GET-categorias-produto) (List(Long)) 
        * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
          * **id:**
          * **codigoSistema:**
          * **codigoInterno:**
          * **codigoBarras:** 
        * **combinacao:** 
          * **combinacoesProdutos:** Lista de objetos complexos
            * **produtos:** Lista de [produtos](https://github.com/Varejonline/api/wiki/GET-Produtos). _(Obrigatório um identificador para o produto)_
              * **id:**
              * **codigoSistema:**
              * **codigoInterno:**
               * **codigoBarras:**
             * **quantidade:** (decimal) _(obrigatório)_


* **item:** ()
  * **--:** todo  ()
* **combinacoes:** ()
  * **--:** todo ()
