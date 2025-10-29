### URLs

> GET https://integrador.varejonline.com.br/apps/api/relatorio-amostra

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **entidadesIds:** lista com os IDs das [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) da saída (long, separado por virgula)  
* **amostraId:** id do [produto](https://github.com/Varejonline/api/wiki/GET-produtos) (long)  
* **distribuicaoId:** id da [distribuição](https://github.com/Varejonline/api/wiki/GET-Distribuicao-amostra) (long)  
* **desde:** data de início da saída (long)  
* **ate:** data de fim da saída (long)  


### Retorno 

* **entidade:** informações da entidade (objeto complexo)  
  * **id:** identificador da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (long)  
  * **nome:** nome da entidade (string)  
  * **documento:** número do documento da entidade (string)  
* **dataSaida:** data da saída (string)  
* **cliente:** informações do cliente (objeto complexo)  
  * **id:** id do [cliente](https://github.com/Varejonline/api/wiki/GET-terceiros) (long)  
  * **nome:** nome do cliente (string)  
  * **documento:** número do documento do cliente (string)  
* **vendedor:** informações do vendedor (objeto complexo)  
  * **id:** id do [vendedor](https://github.com/Varejonline/api/wiki/GET-representantes) (long)
  * **nome:** nome do vendedor (string)  
  * **documento:** número do documento do vendedor (string)  
* **numeroDocumentoSaida:** número do documento da saída de produtos (string)  
* **numeroDocumento:** número do documento da saída de amostras (string)  
* **vinculadoVenda:** indica se a saída está vinculada a uma venda (boolean)  
* **amostra:** informações do produto (objeto complexo)  
  * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
  * **codigoSistema:** código do sistema do produto (string)  
  * **codigoInterno:** código interno do produto (string)  
  * **descricao:** nome ou descrição do produto (string)


### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/relatorio-amostra

```javascript
[
{
        "entidade": {
            "id": 3,
            "nome": "DÉPOSITO CENTRAL",
            "documento": "01.512.104/0081-22"
        },
        "dataSaida": "25-09-2025",
        "cliente": {
            "id": 1,
            "nome": "DIVERSOS",
            "documento": ""
        },
        "vendedor": {
            "id": 2,
            "nome": "EQUIPE QA",
            "documento": "051.266.829-97"
        },
        "quantidade": 1,
        "numeroDocumentoSaida": "37-36",
        "numeroDocumento": "37-36A",
        "vinculadoVenda": false,
        "amostra": {
            "id": 270,
            "codigoSistema": "0463",
            "descricao": "AMOSTRA"
        },
        "nomeDistribuicao": "JUNTO A VENDA"
    }
]
```