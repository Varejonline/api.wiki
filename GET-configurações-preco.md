### URLs

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/configuracoes

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/configuracoes/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

* **id:** id da tabela de preços (long). A tabela de ID "1" é sempre a tabela padrão do sistema.
* **disponivel:** indica se a configuração de preços está disponível para uso no momento da consulta. As tabelas de preços podem ter uma vigência configurável, podendo estar disponíveis apenas entre datas específicas ou durante um período específico do dia (boolean)
* **ativa:** indica se a tabela pode (true) ou não (false) ser aplicada (boolean).
* **tipoCalculo:** indica o modo de cálculo do preço final.
    * DESCONTO
    * ACRESCIMO
    * MARKUP
    * Para instruções sobre como o cálculo é realizado, leia esse [material](https://varejonline.movidesk.com/kb/article/21813/tabela-de-preco?ticketId=&q=tabela)
* **valor:** parâmetro de cálculo do preco final (decimal).
* **idsClassificacoesClientes:** [classificações](https://github.com/Varejonline/api/wiki/GET-classificacoes-clientes) de cliente para as quais a tabela de preços é válida (array). Quando vazio, significa que é válida para todas as classificações.
* **idsEntidades:** ids das [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) para as quais a tabela de preços é válida (array). 
Quando vazio, significa que a tabela é válida para todas as entidades.
* **nome:** nome da configuração de preço (String)
* **permanente:** indica se a tabela é (true) ou não (false) permanente (boolean).
* **promocao:** indica se a tabela é (true) ou não (false) promocional (boolean).
* **excluido:** indica se a tabela foi (true) ou não (false) excluída no sistema (boolean).
* **inicioVigencia:** data inicial na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).
* **fimVigencia:** data final na qual a tabela pode ser aplicada, no formato dd-mm-aaaa hh:mi:ss (string).
* **peso:** indica o peso para que a tabela seja aplicada, quando não informado, é usado o seguinte critério:
    * Tabela padrão: Peso 0
    * Tabela permanente não promocional sem classificação de cliente: Peso 1
    * Tabela com vigência não promocional sem classificação de cliente: Peso 2
    * Tabela permanente não promocional com classificação de cliente: Peso 3
    * Tabela com vigência não promocional com classificação de cliente: Peso 4
    * Tabela permanente promocional sem classificação de cliente: Peso 5
    * Tabela com vigência promocional sem classificação de cliente: Peso 6
    * Tabela permanente promocional com classificação de cliente: Peso 7
    * Tabela com vigência promocional com classificação de cliente: Peso 8

    * O maior peso define o preço que será aplicado na venda do item.
    * Deve ser informado um valor maior que 8 para que o peso informado tenha efeito.

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/configuracoes

```javascript
[
   {
        "id": 75,
        "valor": 20,
        "peso": 2,
        "nome": "DESCONTO SOBRE PADRÃO - TRAINING",
        "tipoCalculo": "DESCONTO",
        "disponivel": true,
        "idsEntidades": [
            2
        ],
        "fimVigencia": "30-09-2023 12:00:00",
        "promocao": false,
        "tabelaReferenciaId": 1,
        "compra": false,
        "ativa": true,
        "inicioVigencia": "11-09-2023 12:00:00",
        "idsClassificacoesClientes": [],
        "tabelaReferenciaNome": "PADRÃO",
        "excluido": false,
        "permanente": false
    },
    {
        "id": 76,
        "valor": 30,
        "peso": 2,
        "nome": "DESCONTO SOBRE PADRÃO - APPAREL",
        "tipoCalculo": "DESCONTO",
        "disponivel": true,
        "idsEntidades": [
            2
        ],
        "fimVigencia": "30-09-2023 12:00:00",
        "promocao": false,
        "tabelaReferenciaId": 1,
        "compra": false,
        "ativa": true,
        "inicioVigencia": "11-09-2023 12:00:00",
        "idsClassificacoesClientes": [],
        "tabelaReferenciaNome": "PADRÃO",
        "excluido": false,
        "permanente": false
    }
]
```