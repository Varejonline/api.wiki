Endpoint para coleta de contas contábeis.

### URLs

> GET https://integrador.varejonline.com.br/apps/api/v2/conta-contabil

> GET https://integrador.varejonline.com.br/apps/api/v2/conta-contabil/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **nome:** Obter a conta com o nome informado

### Retorno

* **id**: id da conta contábil (long)
* **idContaPai**: id da conta contábi pai (long)
* **nome:** nome da conta contábil (string)
* **classificador:** classificador completo da conta (string)
* **contaAcesso:** número de acesso da conta contábil (string)
* **natureza:** natureza da conta contábil (string "CREDITO" ou "DEBITO")
* **tipoConta:** ANALITICA, SINTETICA, SUBCONTA (string)
* **funcaoFinanceiraNome:** Nome da função financeira (string)
* **rateioObrigatorio:** Indica se a conta possui rateio obrigatório (boolean)
* **classificacao:** Classificação da conta (string)
* **permiteSubConta:** Indica se essa conta pode conter subcontas (boolean)
* **subContas:** Lista de subcontas
  * **id:** Id da conta (long)
  * **status:** Status da conta (ATIVO, INATIVO)
  * **nome:** Nome da subconta
  * **acesso:** Código de acesso da subconta

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/v2/conta-contabil/13802

```javascript
{
  "id": 337,
  "funcaoFinanceiraNome": "DESPESAS ",
  "funcaoFinanceiraId": 197,
  "rateioObrigatorio": 1,
  "nome": "DESPESAS OPERACIONAIS",
  "tipoConta": "SINTETICA",
  "planoPadrao": 1,
  "contaAcesso": 60010,
  "classificacao": "DESPESA",
  "acessoSubConta": "  -  ",
  "subContas": [
    {
      "id": 338,
      "status": "ATIVO",
      "nome": "DESPESAS COM PESSOAL",
      "acesso": "DESPESAS COM PESSOAL"
    },
    {
      "id": 368,
      "status": "ATIVO",
      "nome": "DESPESAS COM TERCEIROS",
      "acesso": "DESPESAS COM TERCEIROS"
    },
    {
      "id": 380,
      "status": "ATIVO",
      "nome": "ENCARGOS SOCIAIS - TERCEIROS",
      "acesso": "ENCARGOS SOCIAIS - TERCEIROS"
    }
  ],
  "idContaPai": 336,
  "classificador": "6.10.00.00.00.00.00",
  "natureza": "DEBITO",
  "permiteSubConta": false
}
```