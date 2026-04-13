### URLs

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque

    Obtém todos os ajustes de estoque com retorno paginado

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque/:id

    Obtém um ajuste de estoque por id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **status:** filtra pelo status do ajuste de estoque (ENUM: PENDENTE, EM_PROCESSAMENTO, PROCESSADO, ERRO_PROCESSAMENTO), separados por vírgula
* **desde:** filtra por registros criados/alterados desde uma data específica (string no formato dd/mm/yyyy ou dd/mm/yyyy hh:mm:ss)
* **ate:**  filtra por registros criados/alterados até uma data específica (string no formato dd/mm/yyyy ou dd/mm/yyyy hh:mm:ss)
* **filtroData:** pode ser informado para ser combinado com o filtro desde-ate. Aceita-se "dataAlteracao", "dataCriacao" ou "dataContagem"_(padrão: dataAlteracao)_
* **descricao:** filtra pela descrição do ajuste de estoque (string)
* **tipoMovimento:** filtra pelo tipo do ajuste (ENUM: AJUSTE_PRODUTO, BALANCO_ESTOQUE) 

### Retorno

* **id**: Identificador único do ajuste/balanço de estoque. (Long)
* **status:** PENDENTE, EM_PROCESSAMENTO, PROCESSADO, ERRO_PROCESSAMENTO, EM_EXCLUSAO, ERRO_EXCLUSAO (String)
* **entidade:** Entidade em que o ajuste foi realizado (objeto complexo) (boolean)
  * **id:** (Long)
  * **nome:** (String)
* **descricao:** (string) _(max. 255 chars)_
* **dataContagem:** (dd-MM-aaaa HH:mm:ss) (String)
* **produtos:** Lista de produtos ajustados. (Array de Objetos)
  * **id:** Identificador do item de ajuste.** (Long)
  * **quantidadeAjuste:** Quantidade ajustada (Integer)
  * **quantidadeAnterior:** Quantidade registrada antes do ajuste. (Integer)
  * **produto:** Detalhes do [produto](https://github.com/Varejonline/api/wiki/GET-produtos) ajustado. (Objeto)
    * **id:** ID do produto. (Long)
    * **nome:** nome do produto. (String) _(max. 255 chars)_
    * **codigoSistema:** (String) _(max. 255 chars)_
    * **codigoBarras:** (String) _(max. 255 chars)_
    * **codigoInterno:** (String) _(max. 255 chars)_
* **saidas:** Lista de identificadores de [saídas](https://github.com/Varejonline/api/wiki/GET-saidas) de estoque geradas por este ajuste. (Array de Long)
* **entradas:** Lista de identificadores de [entradas](https://github.com/Varejonline/api/wiki/GET-entradas) de estoque geradas por este ajuste. (Array de Long)
* **zerarEstoqueProdutosRestante:** Indica se o sistema zerou o estoque dos produtos que não foram informados. (Boolean)
* **usuarioResponsavel:** Dados do [usuário](https://github.com/Varejonline/api/wiki/GET-usuarios) que realizou o ajuste. (Objeto)
  * **id:** ID do usuário. (Long)
  * **nome:** Nome do responsável. (String) _(max. 255 chars)_
* **produtosInvalidos:** Produtos que não puderam ser ajustados por algum motivo. (Array de Objetos)
  * **criterioBusca:** Critério utilizado para localizar o produto (ID, CODIGO_SISTEMA, CODIGO_INTERNO, CODIGO_BARRAS). (String) _(max. 25 chars)_
  * **codigoInformado:** Valor informado com base no critério. (String) _(max. 255 chars)_
  * **motivo:** Justificativa para não ajustar o produto. (String) _(max. 255 chars)_
* **tipoMovimento:** Indica o tipo de movimento do balanço. (ENUM: AJUSTE_PRODUTO, BALANCO_ESTOQUE)
* **descricaoMotivoAjuste:** Descrição do motivo de ajuste. (String)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/ajuste-estoque/341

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
            "produto": {
                "id": 2,
                "nome": "Produto 1",
                "codigoSistema": "0002.0001",
                "codigoBarras": "7891343865321"
            },
            "quantidadeAjuste": 5,
            "quantidadeAnterior": 10
        },
        {
            "id": 342,
            "produto": {
                "id": 3,
                "nome": "Produto 2",
                "codigoSistema": "0002.0002",
                "codigoBarras": "7891343865322"
            },
            "quantidadeAjuste": 5,
            "quantidadeAnterior": 10
        }
    ],
    "saidas": [
        95
    ],
    "entradas": [
        10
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
    ],
    "descricaoMotivoAjuste": "Ajuste de estoque",
    "tipoMovimento": "BALANCO_ESTOQUE"
}
```