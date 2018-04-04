### URLs

> GET https://integrador.varejonline.com.br/apps/api/custo-mercadoria

### Parâmetros

* **produtos:** lista de ids dos produtos cujos saldos se deseja obter, separados por vírgula
* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **data:** data do custo desejado, no formato dd-mm-aaaa HH:mm:ss (opcional)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração) (opcional)

### Retorno

* **idProduto:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (long)
* **custoMedio:** custo médio do produto na entidade e data retornada (decimal)
* **data:** data do custo (string)
* **dataAlteracao:** data em que o registro foi calculado ou atualizado (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/custo-mercadoria

```javascript
[
    {
        "idProduto": 1,
        "idEntidade": 1,
        "custoMedio": 88.78,
        "data": "20-02-2018",
        "dataAlteracao": "06-01-2018 14:13:38"
    },
    {
        "idProduto": 1,
        "idEntidade": 2,
        "custoMedio": 79.4,
        "data": "20-02-2018",
        "dataAlteracao": "27-09-2017 20:17:07"
    }
]
```