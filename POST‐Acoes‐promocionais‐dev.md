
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
  * **restricao:** 


  * **faixaFixa:** 
      * **valorBase:** (decimal)
      * **premios:** 
        * **tipoPremio:** [tipo de prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-tipos-pr%C3%AAmio) _(obrigatório)_ (String)
        * **tipoConfiguracao:** [tipo de configuração do prêmio](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%A3o-promocional-configura%C3%A7%C3%A3o-tipo-pr%C3%AAmio) _(obrigatório)_ (String)
        * **produtos:** 
        * **desconto:** 
        * **tipoDesconto:** 
        * **pontoFidelidade:** 
        * **categoriasCliente:** 
        * **categoriasProduto:** 
        * **combinacao:**

      * **ativador:**
        * **produto:**
          * **id:**
          * **codigoSistema:**
          * **codigoInterno:**
          * **codigoBarras:**
        * **categoriasProduto:** (List<Long>)





  * **faixas:** 



* **item:** ()
  * **--:** todo  ()
* **combinacoes:** ()
  * **--:** todo ()
