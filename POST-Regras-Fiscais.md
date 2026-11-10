### URL

> POST https://integrador.varejonline.com.br/apps/api/regras-fiscais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
- **dataVigencia:** data de início de vigência da regra fiscal no formato `dd-MM-yyyy` (string) _(obrigatório)_
- **uf:** sigla da Unidade Federativa de aplicação da regra (string) _(obrigatório)_
- **modalidadeTributacao:** id da [modalidade de tributação](https://github.com/Varejonline/api/wiki/Modalidades-de-tributa%C3%A7%C3%A3o) (long) _(obrigatório)_
- **operacoes:** lista de ids de operações fiscais vinculadas (array de long) _(opcional)_
- **listCstIcms:** lista de códigos CST ou CSOSN de ICMS vinculados (array de string) _(obrigatório)_
- **percentualCreditoPresumido:** alíquota/percentual do crédito presumido (decimal) _(opcional)_ (de 0 a 100, com precisão de duas casas decimais)
- **modalidadeCalculoFiscal:** modalidade de cálculo fiscal do crédito presumido (string) _(obrigatório)_. Valores possíveis:
  - `PERCENTUAL_FIXO` (Percentual fixo)
  - `CARGA_TRIBUTARIA_EFETIVA` (Carga tributária efetiva)
- **produtos:** lista de produtos vinculados à regra fiscal. Utiliza-se o primeiro critério da ordem. (array de objetos) _(opcional)_
  - **id:** id do produto no sistema (long)
  - **codigoSistema:** código do produto no sistema (string)
  - **codigoBarras:** código de barras/EAN do produto (string)
  - **codigoInterno:** código interno/referência do produto (string)
> É obrigatório informar ao menos um dos seguintes códigos, com 8 ou 10 caracteres alfanuméricos.
- **codigoBeneficioFiscal:** código do benefício fiscal (cBenef) (string)
- **codigoRbc:** código do benefício fiscal referente à Redução de Base de Cálculo (string)
- **codigoCreditoPresumido:** código do benefício fiscal referente a Crédito Presumido (string)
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