### URLs

> GET https://integrador.varejonline.com.br/apps/api/servicos

> GET https://integrador.varejonline.com.br/apps/api/servicos/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **categoria:** id da [categoria](https://github.com/Varejonline/api/wiki/GET-categorias-servico) de serviço
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno 

* **id:** id único do serviço (long)
* **descricao:** nome do serviço (string)
* **codigoInterno:** código interno do lojista (string)
* **descontoMaximo:** percentual máximo de desconto do serviço (decimal)
* **comissaoVenda:** percentual máximo de comissão do serviço (decimal)
* **tempoExecucaoMinimo:** tempo de execução mínimo do serviço (long)
* **tipoServicoJson:** serviço de acordo com a tabela federal
    * **id:** Id do tipo do serviço (long)
    * **codigo:** código do serviço na tabela federal (string)
    * **descricao:** descrição do serviço na tabela federal (string)
* **tipoServicoMunicipioJson:** serviço de acordo com a tabela municipal
    * **id:** Id do tipo do serviço (long)
    * **codigo:** código do serviço na tabela municipal (string)
    * **descricao:** descrição do serviço na tabela municipal (string)
* **ativo:** status do serviço (boolean)
* **unidade:** unidade de venda do serviço (string) 
* **codigoSistema:** código de negócio único do serviço (string)
* **classificacao:** classificação do serviço (ISS/ICMS) (string)
* **especificacao:** detalhamento do serviço (string)
* **precoVariavel:** define se possui preço de tabela (false) ou é escolhido no momento da venda (true) (boolean)
* **categoria:** [categoria](https://github.com/Varejonline/api/wiki/GET-categorias-servico) do serviço
    * **id:** id da categoria (long)
    * **codigoSistema:** código da categoria (string)
    * **nome:** nome da categoria (long)
* **precoVenda:** valor de venda (decimal)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/servicos

```javascript[
    {
        "id": 70,
        "descricao": "BANHO INTEGRADO T2",
        "codigoInterno": "9999.0001",
        "descontoMaximo": 99,
        "comissaoVenda": 99,
        "tempoExecucaoMinimo": 30,
        "tipoServicoJson": {
            "id": 55,
            "descricao": "Banhos, duchas, sauna, massagens e congêneres.",
            "codigo": "6.03"
        },
        "tipoServicoMunicipioJson": {
            "id": 472,
            "descricao": "Banhos, duchas, sauna, massagens e congêneres.",
            "codigo": 8532
        },
        "ativo": true,
        "unidade": "SV",
        "codigoSistema": "251.0054",
        "classificacao": "SERVICO_ISS",
        "especificacao": "BANHO INTEGRADO VIA BARRAMENTO",
        "precoVariavel": false,
        "categoria": {
            "id": 1,
            "codigoSistema": 251,
            "nome": "BANHO"
        },
        "precoVenda": 100
    }
]
```