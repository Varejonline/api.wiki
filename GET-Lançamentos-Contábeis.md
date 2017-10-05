Endpoint para coleta de lançamentos contábeis.

### URLs

GET https://integrador.varejonline.com.br/apps/api/lancamento-contabil

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **idOperacaoContabil:** Buscar por id de operação contábil. 

### Retorno

* **id**: id do lançamento contábil (long)
* **data:** data base da operação contábil (string format dd-mm-aaaa)
* **valor:** valor do lançamento contábil (decimal)
* **sequencia:** número sequencial do lançamento dentro da operação contábil (long)
* **idTerceiro:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) associado ao lançamento contábil (long)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) associada à operação contábil (long)
* **numero:** número do lançamento contábil, informado pelo usuário (string)
* **historico:** histórico do lançamento contábil (string - possui quebras de linha "\n")
* **contas:** par de contas contábeis associadas ao lançamento contábil (array)
    * **classificador:** classificador completo da conta (string)
    * **acesso:** número de acesso da conta contábil (string)
    * **natureza:** natureza da conta contábil (string "CREDITO" ou "DEBITO")
* **tipoDocumento:** [Tipo do Documento](https://github.com/Varejonline/api/wiki/Tipos-de-Documentos-Financeiros) que gerou a operação contábil (string)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/lancamento-contabil

<pre>
[
    {
        "id": 80,
        "data": "23-09-2016",
        "valor": 55.58,
        "sequencia": 1,
        "idTerceiro": 1408,
        "idEntidade": 1,
        "numero": "27706.0",
        "historico": "CUPOM FISCAL - 27706",
        "contas": [
            {
                "classificador": "1.01.20.50.01.00.00",
                "acesso": "13501",
                "natureza": "DEBITO"
            },
            {
                "classificador": "1.01.20.90.70.00.00",
                "acesso": "13970",
                "natureza": "CREDITO"
            }
        ],
        "tipoDocumento": "CUPOM FISCAL"
    },
    {
        "id": 81,
        "data": "30-06-2016",
        "valor": 53.19,
        "sequencia": 1,
        "idTerceiro": 606,
        "idEntidade": 1,
        "numero": "9887.0",
        "historico": "CUPOM FISCAL - 9887",
        "contas": [
            {
                "classificador": "1.01.20.50.01.00.00",
                "acesso": "13501",
                "natureza": "DEBITO"
            },
            {
                "classificador": "1.01.20.90.70.00.00",
                "acesso": "13970",
                "natureza": "CREDITO"
            }
        ],
        "tipoDocumento": "CUPOM FISCAL"
    }
]
</pre>