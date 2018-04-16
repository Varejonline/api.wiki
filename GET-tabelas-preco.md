### URLs

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

* **id:** id da tabela de preços (long). A tabela de ID "1" é sempre a tabela padrão do sistema.

* **nome:** nome da tabela de preço (String)

* **idsEntidades:** ids das [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) para as quais a tabela de preços é válida (array). 
Quando vazio, significa que a tabela é válida para todas as entidades.

* **idsClassificacoesClientes:** ids das classificações de cliente para as quais a tabela de preços é válida (array). Quando vazio, significa que é válida para todas as classificações.

* **disponivel:** indica se a tabela de preços está disponível para uso no momento da consulta. As tabelas de preços podem ter uma vigência configurável, podendo estar disponíveis apenas entre datas específicas ou durante um período específico do dia (boolean)

* **ativo:** indica se a tabela pode (true) ou não (false) ser aplicada (boolean).

* **excluido:** indica se a tabela foi (true) ou não (false) excluída no sistema (boolean).

* **inicioVigencia:** data inicial na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).

* **fimVigencia:** data final na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).


### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

```javascript
[
   {
        "id": 2,
        "idsClassificacoesClientes": [],
        "nome": "PROMOCAO1",
        "disponivel": false,
        "idsEntidades": [
            17, 1, 2, 3, 18, 4, 5, 9, 10, 11, 15
        ],
        "ativo": false,
        "inicioVigencia": "31-03-2017 12:00:00",
        "fimVigencia": "19-02-2050 12:00:00",
        "excluido": false
    },
    {
        "id": 1,
        "idsClassificacoesClientes": [],
        "nome": "PADRÃO",
        "disponivel": true,
        "idsEntidades": [],
        "ativo": true,
        "excluido": false
    }
]
```