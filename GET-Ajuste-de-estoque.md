### URLs

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **status:** filtra pelo status do ajuste de estoque (enum: PENDENTE, EM_PROCESSAMENTO, PROCESSADO, ERRO_PROCESSAMENTO), separados por vírgula
* **classes:** lista de [classes](https://github.com/Varejonline/api/wiki/Classes-de-Terceiro) de terceiro desejadas, separadas por vírgula.
* **desde:** filta por registros criados/alterados desde uma data específica (String no formato dd/mm/yyyy ou dd/mm/yyyy hh:mm:ss)
* **ate:**  filta por registros criados/alterados até uma data específica (string no formato dd/mm/yyyy ou dd/mm/yyyy hh:mm:ss)
* **filtroData:** pode ser informado para ser combinado com o filtro desde-ate. Aceita-se "dataAlteracao", "dataCriacao" ou "dataContagem"_(padrão: dataAlteracao)_
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **descricao:** filtra pela descrição do ajuste de estoque (string)
### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque/341


# ENDPOINT EM DESENVOLVIMENTO

```javascript
{
    "id": 341,
    "status": "PROCESSADO",
    "entidade": {
        "id": 1,
        "nome": "ENTIDADE SIMPLES NACIONAL"
    },
    "dataAlteracao": "29-05-2025 15:36:14",
    "descricao": "Ajuste teste A",
    "dataContagem": "29-05-2025 12:00:00",
    "produtos": [
        {
            "id": 341,
            "status": "AJUSTADO",
            "quantidadeAjuste": 5,
            "produto": {
                "id": 2,
                "codigoSistema": "0002.0001",
                "codigoBarras": "7891343865321"
            },
            "quantidadeAnterior": 10
        }
    ],
    "saidas": [
        95
    ],
    "zerarEstoqueProdutosRestante": false,
    "usuarioResponsavel": {
        "id": 1,
        "nome": "EQUIPE QA"
    },
    "produtosInvalidos": [
        {
            "criterioBusca": "ID",
            "codigoInformado": "1"
            "motivo": "contagens[0].produto: Não é possível realizar ajuste de estoque para produto base de grade."
        }
    ]
}
```