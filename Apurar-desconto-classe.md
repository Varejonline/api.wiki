### URL

> POST https://integrador.varejonline.com.br/apps/api/desconto-classe/apurar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **entidade:** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (obrigatório) (objeto complexo)
    * **id:** id da entidade (opcional) (long)
    * **documento:** documento da entidade (opcional) (string)
* **terceiro:** Informar o id ou documento do cliente (obrigatório) (objeto complexo)
    * **id:**  id do [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) (long)
    * **documento:** documento do [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) (string)

### Retorno

* **id:** id da conta (long)
* **dataAlteracao:** última data de alteração do conta a pagar, no formato dd-mm-aaaa hh:mi:ss (string)
* **idProvisao:** id da provisão associadas as parcelas
* **entidade:** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) que será paga  (objeto complexo)
    * **id:** id da entidade (long)
    * **nome:** nome da entidade (string)
    * **documento:** documento da entidade (string)

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/desconto-classe/apurar

'Content-Type'='application/json'
```javascript
{
    "terceiro": { // Informar ID ou Documento
        "id": 1,
        "documento": "000.000.000-00"
    },
    "entidade": {
        "id": 1
    }
}
```