### URLs

> GET https://integrador.varejonline.com.br/apps/api/conferencias-caixa

> GET https://integrador.varejonline.com.br/apps/api/conferencias-caixa/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **representantes:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Representantes) 
* **instalacoes:**  lista de ids das instalações desejadas, separados por vírgula
* **operacoes:**  lista de [operações](https://github.com/Varejonline/api/wiki/conferencias-caixa-operacoes) separadas por vírgula

### Retorno

* **id:** identificador da conferência de caixa (long)
* **dataOperacao:** data em que a operação foi efetuada, no formato dd-mm-aaaa hh:mi:ss (string)
* **motivo:** motivo das operações SANGRIA ou SUPRIMENTO (string)
* **observacao:** observação das operações SANGRIA ou SUPRIMENTO (string)
* **valorDinheiro:** valor em dinheiro para as operações ABERTURA, SANGRIA ou SUPRIMENTO (decimal)
* **valorCheque:** valor em cheque para as operações ABERTURA, SANGRIA ou SUPRIMENTO (decimal)

* **entidade:** dados da entidade
  * **id:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (long)
  * **nome:** nome da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (string)
  * **documento:** CNPJ formatado da loja associada a [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) (string)
* **representante:** dados da o representante 
  * **id:** id do [representante](https://github.com/Varejonline/api/wiki/GET-representantes) (long)
  * **nome:** nome do [representante](https://github.com/Varejonline/api/wiki/GET-representantes) (string)
  * **documento:** documento do [representante](https://github.com/Varejonline/api/wiki/GET-representantes) (string)
* **terminal:** nome do terminal (string)
* **operacao:** [operação](https://github.com/Varejonline/api/wiki/conferencias-caixa-operacoes) de caixa (string)
* **instalacao:** id da instalação (long)
* **statusConferencia:** [status](https://github.com/Varejonline/api/wiki/conferencias-caixa-status) da conferência de caixa (string)
* **fechamentoCaixa:** informações da operação FECHAMENTO de caixa
  * **observacao:** Observação do fechamento de caixa (string)
  * **informadoDinheiro:** valor informado em dinheiro (decimal)
  * **informadoPix:** valor informado em pix (decimal)
  * **informadoChequePrazo:** valor informado em cheque à prazo (decimal)
  * **informadoChequeAVista:** valor informado em cheque à vista (decimal)
  * **informadoCrediario:** valor informado em crediário (decimal)
  * **informadoCartaoCredito:** valor informado cartão de crédito (decimal)
  * **informadoCartaoDebito:** valor informado em cartão de débito (decimal)
  * **informadoCartaoOutros:** valor informado em outros cartões (decimal)
  * **informadoAdiantamento:** valor informado em adiantamentos (decimal)
  * **informadoValeTroca:** valor informado em vale troca (decimal)
  * **calculadoDinheiro:** valor calculado em dinheiro (decimal)
  * **calculadoPix:** valor calculado em pix (decimal)
  * **calculadoChequePrazo:** valor calculado em cheque à prazo (decimal)
  * **calculadoChequeAVista:** valor calculado em cheque à vista (decimal)
  * **calculadoCrediario:** valor calculado em crediário (decimal)
  * **calculadoCartaoCredito:** valor calculado cartão de crédito (decimal)
  * **calculadoCartaoDebito:** valor calculado em cartão de débito (decimal)
  * **calculadoCartaoOutros:** valor calculado em outros cartões (decimal)
  * **calculadoAdiantamento:** valor calculado em adiantamentos (decimal)
  * **calculadoValeTroca:** valor calculado em vale troca (decimal)



### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/conferencias-caixa

```javascript
{  
        "id": 1,
        "dataOperacao": "06/09/2017 10:39:50",
        "entidade": {
            "id": 1,
            "nome": "ENTIDADE EXEMPLO",
            "documento": "00.000.000/0001-11"
        },
        "representante": {
            "id": 1,
            "nome": "REPRESENTANTE EXEMPLO",
            "documento": "000.000.000-00"
        },
        "terminal": "PDV4",
        "operacao": "FECHAMENTO",
        "instalacao": 1,
        "statusConferencia": "CONFERIDO_AUTOMATICAMENTE",
        "fechamentoCaixa": {
            "informadoDinheiro": 0,
            "informadoPix": 0,
            "informadoChequePrazo": 0,
            "informadoChequeAVista": 0,
            "informadoCrediario": 0,
            "informadoCartaoCredito": 0,
            "informadoCartaoDebito": 0,
            "informadoCartaoOutros": 0,
            "informadoAdiantamento": 0,
            "informadoValeTroca": 0,
            "calculadoPix": 0,
            "calculadoCrediario": 0,
            "calculadoDinheiro": 0,
            "calculadoChequePrazo": 0,
            "calculadoCartaoOutros": 0,
            "calculadoValeTroca": 0,
            "calculadoCartaoDebito": 0,
            "calculadoChequeAVista": 0,
            "calculadoAdiantamento": 0,
            "calculadoCartaoCredito": 0
        }
 }
```