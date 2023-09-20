
> POST https://integrador.varejonline.com.br/apps/api/acoes-promocionais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **nome:** (String) _(obrigatório)_
* **localizador:** (String) _(obrigatório)_
* **objetivo:** [objetivo](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-objetivos) da ação promocional (String) _(obrigatório)_
* **vigenciaInicial:** (string dd-MM-yyyy) _(obrigatório)_
* **vigenciaFinal:**  (string dd-MM-yyyy) _(obrigatório)_
* **considerarTodoEstoque:**  (boolean) _(opcional, padrão: false)_
* **entidades:** Lista de [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) (objeto complexo) _(obrigatório)_
  * **id:** (Long) _(obrigatório)_
* **ativa :** (boolean)  _(opcional, padrão: true)_
* **motivoDesconto:** (string) _(opcional)_
* **franquias:**  Lista de [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) (objeto complexo) _(opcional)_
  *   **id:** _(opcional)_
  *   **documento:** com/sem formatação _(opcional)_
* **regra:** (objeto complexo) _(obrigatório)_
  * **modalidade:** QUANTIDADE, VALOR ou COMBINACAO (String) _(obrigatório)_
  * **faixaFixa:** 
  * **faixas:** 
  * **restricao:** 



* **item:** ()
  * **--:** todo  ()
* **combinacoes:** ()
  * **--:** todo ()
