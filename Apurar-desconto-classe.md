### URL

> POST https://integrador.varejonline.com.br/apps/api/desconto-classe/apurar

Apura o desconto de classe disponível para um [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) em uma [entidade](https://github.com/Varejonline/api/wiki/GET-entidades). Retorna os percentuais de desconto de produtos e serviços configurados para a classe/categoria do terceiro e, quando o desconto controla limites, o saldo de desconto ainda disponível no período de controle vigente.

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **terceiro:** Informar o id ou documento do cliente (obrigatório) (objeto complexo). _Utiliza-se o primeiro critério da ordem._
  * **id:** id do cliente (long)
  * **documento:** documento do cliente (string)

* **entidade:** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) na qual o desconto será apurado (obrigatório) (objeto complexo)
  * **id:** id da entidade (obrigatório) (long)

### Retorno

Sucesso HTTP 200 OK:

Retorna um Json com o desconto de classe apurado, contendo:

* **descontoClasseId:** id do desconto de classe encontrado (long)
* **terceiro:** cliente para o qual o desconto foi apurado (objeto complexo)
  * **id:** id do cliente (long)
  * **nome:** nome do cliente (string)
  * **documento:** documento formatado do cliente (string)
* **entidade:** entidade na qual o desconto foi apurado (objeto complexo)
  * **id:** id da entidade (long)
  * **nome:** nome da entidade (string)
  * **documento:** documento formatado da empresa da entidade (string)
* **terceiroClasse:** classe do cliente à qual o desconto pertence (string) (CLIENTE, COOPERADO, ACIONISTA, FORNECEDOR, FUNCIONARIO, OUTROS, PRESTADOR_SERVICO, SOCIO_PROPRIETARIO, TECNICO)
* **terceiroCategoria:** nome da categoria (classificação) do cliente à qual o desconto pertence. _Nulo quando o desconto não é restrito a uma categoria._ (string)
* **percentualProduto:** percentual de desconto aplicável aos produtos (decimal)
* **percentualServico:** percentual de desconto aplicável aos serviços (decimal). _Retorna 0 quando o desconto controla limites, ainda há saldo para produtos e não há mais saldo para serviços._
* **controlaLimites:** indica se o desconto de classe controla limites de valor por período (boolean)
* **valorLimiteProduto:** valor máximo de desconto em produtos permitido no período de controle (decimal)
* **valorDisponivelProduto:** valor de desconto em produtos ainda disponível no período de controle vigente (decimal). _Retornado apenas quando **controlaLimites** for true._
* **valorLimiteServico:** valor máximo de desconto em serviços permitido no período de controle (decimal)
* **valorDisponivelServico:** valor de desconto em serviços ainda disponível no período de controle vigente (decimal). _Retornado apenas quando **controlaLimites** for true._
* **aplicacaoUnicaPeriodo:** indica se o desconto pode ser aplicado uma única vez por período. _Quando true e já houver desconto consumido no período, o valor disponível retorna 0._ (boolean)
* **periodoControle:** período de controle dos limites (string) (DIARIO, SEMANAL, MENSAL, MENSAL_COM_CORTE, TRIMESTRAL, ANUAL)
* **periodoControleDiaCorte:** dia do mês em que o período se inicia, usado quando **periodoControle** for MENSAL_COM_CORTE (int)

**Cálculo do valor disponível**

Quando **controlaLimites** for true, o valor disponível é calculado por:

> valorDisponivel = valorLimite − (desconto de classe já consumido em pedidos/vendas + desconto de classe reservado em orçamentos)

* São considerados apenas os documentos do mesmo cliente, entidade e desconto de classe, emitidos a partir do início do período de controle vigente:
  * **DIARIO:** dia atual
  * **SEMANAL:** primeiro dia da semana atual
  * **MENSAL:** dia 1 do mês atual
  * **MENSAL_COM_CORTE:** último dia de corte já atingido (no mês atual ou no anterior)
  * **TRIMESTRAL:** dia 1 do primeiro mês do trimestre atual
  * **ANUAL:** dia 1 de janeiro do ano atual
* O cálculo é feito separadamente para produtos e serviços.
* O valor disponível nunca é negativo: se o consumo ultrapassar o limite, retorna 0.

Requisição inválida:

* HTTP STATUS 404 – NOT FOUND
* Body: mensagem de erro. Situações:
  * cliente não encontrado pelo id/documento informado: _Terceiro inválido. Por favor, verifique os dados informados._
  * entidade não encontrada: _Entidade inexistente ou com acesso restrito._
  * nenhum desconto de classe configurado para a classe/categoria do cliente na entidade: _Nenhum desconto de classe encontrado para os termos buscados._

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/desconto-classe/apurar

> 'Content-Type'='application/json'

```javascript
{
    "terceiro": {
        "id": 1,
        "documento": "000.000.000-00"
    },
    "entidade": {
        "id": 1
    }
}
```

Retorno:

```javascript
{
    "terceiro": {
        "id": 1,
        "nome": "NOME DO CLIENTE",
        "documento": "000.000.000-00"
    },
    "entidade": {
        "id": 1,
        "nome": "LOJA CENTRO",
        "documento": "00.000.000/0000-00"
    },
    "descontoClasseId": 10,
    "terceiroClasse": "CLIENTE",
    "terceiroCategoria": "OURO",
    "percentualProduto": 10.00,
    "valorLimiteProduto": 500.00,
    "valorDisponivelProduto": 320.50,
    "percentualServico": 5.00,
    "valorLimiteServico": 200.00,
    "valorDisponivelServico": 200.00,
    "controlaLimites": true,
    "aplicacaoUnicaPeriodo": false,
    "periodoControle": "MENSAL",
    "periodoControleDiaCorte": 0
}
```
