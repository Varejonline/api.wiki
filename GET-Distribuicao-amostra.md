### URLs

> GET https://integrador.varejonline.com.br/apps/api/distribuicao-amostra

> GET https://integrador.varejonline.com.br/apps/api/distribuicao-amostra/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **apenasVigenciaPermanente:** apenas distribuições com vigência permanente (boolean)
* **somenteAtivos:** apenas distribuições que estão ativas (boolean)
* **observacao:** observação da distribuição (string)
* **idObjetivo:** id do [objetivo comercial](https://github.com/Varejonline/api/wiki/GET-Objetivo-comercial) (Long)


### Retorno 

* **id:** identificador da distribuição (Long)  
* **entidades:** informações das entidades (objeto complexo)  
  * **id:** identificador da entidade (Long)  
  * **nome:** nome da entidade (String)  
  * **documento:** número do documento da entidade (String)  
* **descricao:** descrição da distribuição (String)  
* **objetivo:** [objetivo comercial](https://github.com/Varejonline/api/wiki/GET-Objetivo-comercial) (objeto complexo)  
  * **id:** identificador do objetivo (Long)  
  * **nome:** nome do objetivo (String)  
* **vigenciaPermanente:** indica se a vigência é permanente (Boolean)  
* **vigenciaInicial:** data de vigência inicial (String)  
* **vigenciaFinal:** data de vigência final (String)  
* **observacao:** observação da distribuição (String)  
* **considerarTodoEstoque:** indica se será considerado todo o estoque (Boolean)  
* **unicaPorCliente:** caso considere todo o estoque, indica se será única por cliente (Boolean)  
* **ativo:** indica se a distribuição está ativa (Boolean)  
* **dadosProdutos:** informações dos produtos (objeto complexo)  
  * **produto:** (obrigatório se existir itens. Informar um dos critérios para busca do produto. Utiliza-se o primeiro critério da ordem)
       * **id:** id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos) (long)
       * **codigoSistema:** código de sistema do produto. (string)
       * **codigoInterno:** código interno do produto. (string)
       * **codigoBarras:** código de barras do produto. (string)
  * **limitarQuantidade:** indica se a quantidade será limitada (Boolean)  
  * **quantidadeDistribuir:** se for limitada, quantidade que será distribuída (Number)  
  * **unicaPorCliente:** indica se será única por cliente (Boolean)


### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/distribuicao-amostra

```javascript
[
    {
        "id": 1,
        "descricao": "Junto a venda",
        "dadosProdutos": [],
        "ativo": true,
        "considerarTodoEstoque": true,
        "vigenciaPermanente": true,
        "unicaPorCliente": false
    }
]
```