### URLs

GET https://integrador.varejonline.com.br/apps/api/servicos

GET https://integrador.varejonline.com.br/apps/api/servicos/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **categoria:** id da [categoria](https://github.com/Varejonline/api/wiki/GET-categorias-servico) de serviço
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno 

* **id:** id único do serviço (long)
* **codigoSistema:** código de negócio único do serviço (string)
* **tempoExecucaoMinimo:** tempo de execução mínimo do serviço (long) (não obrigatório)
* **tipoServicoJson:** serviço de acordo com a tabela federal
    * **id:** Id do tipo do serviço (long)
    * **codigo:** código do serviço na tabela federal (string)
    * **descricao:** descrição do serviço na tabela federal (string)
* **ativo:** status do serviço (boolean)
* **precoVariavel:** define se possui preço de tabela (false) ou é escolhido no momento da venda (true) (boolean)
* **codigoInterno:** código interno do lojista (string)
* **especificacao:** detalhamento do serviço (string)
* **categoria:** [categoria](https://github.com/Varejonline/api/wiki/GET-categorias-servico) do serviço
    * **id:** id da categoria (long)
    * **codigoSistema:** código da categoria (string)
    * **nome:** nome da categoria (long)
* **descontoMaximo:** percentual máximo de desconto do serviço (decimal)
* **comissaoVenda:** percentual máximo de comissão do serviço (decimal)
* **classificacao:** classificação do serviço (ISS/ICMS) (string)
* **precoVenda:** valor de venda (decimal)
* **unidade:** unidade de venda do serviço (string) 
* **descricao:** nome do serviço (string)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/servicos

<pre>[
    {
        "id": 70,
        "codigoSistema": "251.0054",
        "tempoExecucaoMinimo": 30,
        "tipoServicoJson": {
            "id": 55,
            "codigo": "6.03",
            "descricao": "Banhos, duchas, sauna, massagens e congêneres."
        },
        "ativo": true,
        "precoVariavel": false,
        "codigoInterno": "9999.0001",
        "especificacao": "BANHO INTEGRADO VIA BARRAMENTO",
        "categoria": {
            "id": 1,
            "codigoSistema": 251,
            "nome": "BANHO"
        },
        "descontoMaximo": 99,
        "comissaoVenda": 99,
        "classificacao": "SERVICO_ISS",
        "precoVenda": 100,
        "unidade": "SV",
        "descricao": "BANHO INTEGRADO T2"
    }
]</pre>