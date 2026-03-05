O EPC (estoque por etiqueta) tem como objetivo o controle de estoque utilizando etiquetas de EPC (código eletrônico de produto) através da leitura da etiqueta.

### URLs

> GET https://integrador.varejonline.com.br/apps/api/epcs

### Parâmetros
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **produtos:** lista de ids dos produtos cujos saldos se deseja obter (Long, separados por vírgula)
* **entidades:** ids das [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) (long) (opcional)
* **epc:** Identificador do EPC que será retornado (String)
* **status:** Identificador do [status](https://github.com/Varejonline/api/wiki/Status-de-EPC) utilizado para filtrar os EPCs a serem retornados (String)

### Retorno

* **id:** id do EPC (long)
* **epc:** código único do EPC (string)
* **status:** status atual do EPC (string)
* **statusImpressao:** status de impressao do EPC (PENDENTE, IMPRESSO) (string)
* **origem:** [origem](https://github.com/Varejonline/api/wiki/Origens-de-EPC) da geração ou movimentação do EPC (string)
* **numeroDocumentoOrigem:** número do documento que originou o EPC (string)
* **dataCriacao:** data e hora de criação do registro (string)
* **dataAlteracao:** data e hora da última alteração do registro (string)
* **produto:** dados do produto envolvido (objeto complexo)
    * **id:** id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **descricao:** id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoSistema:** Código Sistema da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoInterno:** Código Interno da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoBarras:** Código de Barras da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
* **entidade:** entidade do EPC envolvido (objeto complexo)
    * **id:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-Entidades)
    * **nome:** nome da [entidade](https://github.com/Varejonline/api/wiki/GET-Entidades)
    * **documento:** CNPJ da [empresa](https://github.com/Varejonline/api/wiki/GET-Empresas)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/epcs?status=ATIVO&produtoId=693&entidadeId=1

```javascript

[
    {
        "dataCriacao": "24/02/2026 11:21:19",
        "entidade": {
            "documento": "29.062.214/0001-74",
            "id": 1
        },
        "produto": {
            "codigoSistema": "MNMKD46-PD",
            "codigoInterno": "MNMKD46-PD",
            "codigoBarras": "4895235206077",
            "descricao": "HASHI PARA TREINAMENTO KIDS PANDA PEBBLE - CINZA",
            "id": 693
        },
        "status": "ATIVO",
        "dataAlteracao": "24/02/2026 11:21:19",
        "numeroDocumentoOrigem": "000002/2026",
        "statusImpressao": "IMPRESSO",
        "origem": "AJUSTE_ESTOQUE",
        "epc": "11111111111111111111111111111111",
        "id": 61
    }
]
```