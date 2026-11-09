### URL

> POST https://integrador.varejonline.com.br/apps/api/regras-fiscais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
- **dataVigencia:** data de início de vigência da regra fiscal no formato `dd-MM-yyyy` (string)
- **uf:** sigla da Unidade Federativa de aplicação da regra (string)
- **modalidadeTributacao:** id da [modalidade de tributação](https://github.com/Varejonline/api/wiki/Modalidades-de-tributa%C3%A7%C3%A3o) (long)
- **operacoes:** lista de ids de operações fiscais vinculadas (array de long)
- **listCstIcms:** lista de códigos CST ou CSOSN de ICMS vinculados (array de string)
- **codigoBeneficioFiscal:** código do benefício fiscal (cBenef) (string)
- **codigoRbc:** código do benefício fiscal referente à Redução de Base de Cálculo (string)
- **codigoCreditoPresumido:** código do benefício fiscal referente a Crédito Presumido (string)
- **percentualCreditoPresumido:** alíquota/percentual do crédito presumido (decimal)
- **modalidadeCalculoFiscal:** modalidade de cálculo fiscal do crédito presumido (string). Valores possíveis:
  - `PERCENTUAL_FIXO` (Percentual fixo)
  - `CARGA_TRIBUTARIA_EFETIVA` (Carga tributária efetiva)
- **produtos:** lista de produtos vinculados à regra fiscal (array de objetos). Cada objeto aceita:
  - **id:** id do produto no sistema (long)
  - **codigoSistema:** código do produto no sistema (string)
  - **codigoInterno:** código interno/referência do produto (string)
  - **codigoBarras:** código de barras/EAN do produto (string)

### Retorno

Sucesso:
- HTTP STATUS 201 – CREATED
- Body: id da regra fiscal gerada

Requisição inválida: 
- HTTP STATUS 400 – BAD REQUEST
- Body: mensagem de erro

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/regras-fiscais

'Content-Type'='application/json'

```javascript
{
  "dataVigencia": "01-01-2027",
  "uf": "SC",
  "modalidadeTributacao": 1,
  "operacoes": [
    10,
    15
  ],
  "listCstIcms": [
    "20",
    "40"
  ],
  "codigoBeneficioFiscal": "SC000001",
  "codigoRbc": "SC800001",
  "codigoCreditoPresumido": "SC820001",
  "percentualCreditoPresumido": 5.0,
  "modalidadeCalculoFiscal": "PERCENTUAL_FIXO",
  "produtos": [
    {
      "id": 10523
    },
    {
      "codigoBarras": "7891234567890"
    }
  ]
}