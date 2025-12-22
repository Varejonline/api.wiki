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
* **nome:** nome da conta contábil (string)
* **classificador:** classificador completo da conta (string)
* **contaAcesso:** número de acesso da conta contábil (string)
* **natureza:** natureza da conta contábil (string "CREDITO" ou "DEBITO")
* **tipoConta:** ANALITICA, SINTETICA, SUBCONTA (string)
* **funcaoFinanceiraNome:** ANALITICA, SINTETICA, SUBCONTA (string)
* **rateioObrigatorio:** ANALITICA, SINTETICA, SUBCONTA (string)
* **classificacao:** ANALITICA, SINTETICA, SUBCONTA (string)
* **permiteSubConta:** ANALITICA, SINTETICA, SUBCONTA (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/v2/conta-contabil/13802

```javascript
{
    "id": 721,
    "nome": "13802 CRÉDITOS C/C ENTIDADES",
    "acesso": "13802",
    "natureza": "CREDITO",
    "tipoConta": "SINTETICA",
    "classificador": "1.01.20.80.02.00.00",
    "contaAcessoExterna" "99-55"
}
```