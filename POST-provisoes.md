Endpoint para geração de provisões e parcelas a pagar ou receber.

A definição do tipo de provisão (pagar ou receber) é estabelecida pela configuração do lançamento padrão utilizado.
Caso seja informado um [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) para a provisão, o [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) do lançamento padrão será desconsiderado. Da mesma forma, caso sejam informadas parcelas para a provisão, será desconsiderada a configuração presente no lançamento padrão.

### URL

> POST https://integrador.varejonline.com.br/apps/api/provisoes-contas

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **idLancamentoPadrao:** id do lançamento padrão em que esta provisão será baseada (long) _(obrigatório)_
* **idEntidade:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) para a qual esta provisão será feita (long) _(obrigatório)_
* **idTerceiro:** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) a quem se destina a provisão (long)
* **data:**  data da provisão 'dd-mm-aaaa' (string) _(obrigatório)_
* **valor:**  valor da provisão (decimal) _(obrigatório)_
* **historico:** Histórico de controle para os lançamentos contábeis (string)
* **parcelas:** definição das parcelas da provisão (Quando definido, não é usada a configuração do lançamento padrão)
     * **numero:** Número da parcela (long) _(obrigatório)_
     * **valor:** Valor da parcela (decimal) _(obrigatório)_
     * **dataVencimento:** Data de vencimento da parcela 'dd-mm-aaaa' (string) _(obrigatório)_


### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da provisão gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/provisoes-contas

'Content-Type'='application/json'

```javascript
{
    "data": "03-04-2017",
    "idLancamentoPadrao": 1009,
    "valor" : 20.0,
    "idEntidade" : 1,
    "idTerceiro" : 1,
    "historico" : "Criacao de Provisao a Pagar com parcelas definidas",
    "parcelas" : [
        {
            "numero" : 1,
            "valor" : 10.00,
            "dataVencimento" : "03/05/2017"
        },
        {
            "numero" : 2,
            "valor" : 10.00,
            "dataVencimento" : "03/06/2017"
        }
    ]
}
```