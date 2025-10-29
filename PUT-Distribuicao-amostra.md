### URLs

> PUT https://integrador.varejonline.com.br/apps/api/distribuicao-amostra/:id

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **id:** identificador da distribuição (Long)  
* **entidades:** informações das entidades (objeto complexo)  
  * **id:** identificador da entidade (Long)  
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


### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id do produto gerado.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/distribuicao-amostra/:id

```javascript
{
    "descricao": "Abaixar estoque",
    "entidades": [
        {
            "id": 3,
        },
        {
            "id": 9,
        }
    ],
    "dadosProdutos": [
        {
            "produto": {
                "id": 269
            },
            "unicaPorCliente": false,
            "limitarQuantidade": true,
            "quantidadeDistribuir": 5
        }
    ],
    "objetivo": {
        "id": 1
    },
    "observacao": "TESTE",
    "considerarTodoEstoque": false,
    "unicaPorCliente": false,
    "vigenciaPermanente": true
}
```