### Descrição

É possível criar reservas de estoque para orçamentos de venda realizados no sistema. Durante a operação do sistema, o saldo reservado ficará bloqueado para venda até que o orçamento seja convertido em pedido ou seja cancelado.

### URLs

> GET https://integrador.varejonline.com.br/apps/api/reserva-estoque

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **somenteAtivas:** Permite filtrar somente reservas ativas (true) ou todas (false) (Boolean Opcional)

### Retorno

* **id**: id da reserva de estoque (long)
* **qtde:** quantidade reservada (decimal)
* **idEntidade:** [Entidade](https://github.com/Varejonline/api/wiki/GET-entidades) na qual foi registrada a reserva (long)
* **produto:** dados do produto devolvido (objeto complexo)
    * **id:** id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoSistema:** Código Sistema da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoInterno:** Código Interno da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
    * **codigoBarras:** Código de Barras da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
* **idOrcamentoItem:** Id do item de orçamento reservado (long)
* **idOrcamento:** Id do [orçamento](https://github.com/Varejonline/api/wiki/GET-Orcamentos) para o qual foi realizada a reserva (long)
* **dataAlteracao:** Última data de alteração da reserva de estoque, no formato dd-mm-aaaa hh:mi:ss
* **dataValidade:** Data de validade da reserva de estoque, no formato dd-mm-aaaa hh:mi:ss
* **ativo**: Indica se a reserva está ativa ou não (boolean)
* **deletado**: Indica se a reserva está deletada ou não (boolean)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/reserva-estoque

```javascript
[
   {
      "id":1,
      "qtde":2.0,
      "idEntidade": 2,
      "produto": {
          "id":9342,
          "codigoSistema":"0001.0001",
          "codigoInterno":"",
          "codigoBarras":""
      },
      "idOrcamentoItem": 22345,
      "idOrcamento": 1200,
      "dataAlteracao":"21-09-2018 15:28:05",
      "dataValidade":"21-10-2018 15:28:05",
      "ativo":true,
      "deletado":false
   }
]
```