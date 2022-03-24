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
* **representantes:**  lista de ids dos [representantes](https://github.com/Varejonline/api/wiki/GET-representantes) desejados, separados por vírgula
* **instalacoes:**  lista de ids das instalações desejadas, separados por vírgula
* **operacoes:**  lista das operações: ABERTURA, FECHAMENTO, SANGRIA ou SUPRIMENTO. Separadas por vírgula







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
        "terminal": "PDV4",
        "operacao": "FECHAMENTO",
        "instalacao": 1,
        "representante": {
            "id": 1,
            "nome": "REPRESENTANTE EXEMPLO",
            "documento": "000.000.000-00"
        },
        "statusConferencia": "CONFERIDO_AUTOMATICAMENTE",
        "fechamentoCaixa": {
            "informadoDinheiro": 0,
            "informadoPix": 0,
            "informadoChequePrazo": 0,
            "informadoCartaoOutros": 0,
            "informadoChequeAVista": 0,
            "informadoCrediario": 0,
            "informadoCartaoCredito": 0,
            "informadoCartaoDebito": 0,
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