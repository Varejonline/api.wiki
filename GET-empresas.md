### URLs

> GET https://integrador.varejonline.com.br/apps/api/empresas

> GET https://integrador.varejonline.com.br/apps/api/empresas/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **campoCustomizadoNome:** Nome de um campo customizado que pode ser encontrando no endpoint [GET Campos Customizados](https://github.com/Varejonline/api/wiki/GET-Campos-Customizados)
* **campoCustomizadoValor:** Irá filtrar o valor do campo informado na propriedade **campoCustomizadoNome** (Só filtra valores contidos na estrutura de **valoresPrimitivo**)

### Retorno

* **id:** id da empresa (long)
* **nome:** nome da empresa (string)
* **entidades:** lista de entidades da empresa com as mesmas propriedades do [GET-Entidades](https://github.com/Varejonline/api/wiki/GET-entidades)
* **documento:** cpf ou cnpj da empresa formatado (string)
* **ativa:** indica se a empresa está ativa (boolean)
* **idTerceiro** id do [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) associado com a empresa (long)
* **camposCustomizados:** Define os valores da estrutura de [campos customizados](https://github.com/Varejonline/api/wiki/GET-Campos-Customizados) da base.
  * **id:** id do terceiro associado aos valores informados (long)
  * **valoresPrimitivo:** valores dos campos customizados [primitivos](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados)
    * **id:** id do campo customizado (long)
    * **value:** valor do campo customizado (object - varia conforme tipagem do campo)
    * **type:** [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) do campo customizado (string)
  * **valoresComposicao:** valores dos campos customizados do [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) COMPOSICAO
    * **id:** id do campo customizado (long)
    * **valores:** lista de valores primitivos 
      * **id:** id do campo customizado (long)
      * **value:** valor do campo customizado (object - varia conforme tipagem do campo)
      * **type:** [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) do campo customizado (string)
  * **valoresLista:** valores dos campos customizados do [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) LISTA 
    * **campoId:** id do campo customizado retornado pela lista (long)
    * **valoresPrimitivo:** lista de valores primitivos 
      * **id:** id do campo customizado (long)
      * **value:** valor do campo customizado (object - varia conforme tipagem do campo)
      * **type:** [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) do campo customizado (string)
    * **valoresComposicao:** valores dos campos customizados do [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) COMPOSICAO
      * **id:** id do campo customizado (long)
      * **valores:** lista de valores primitivos 
        * **id:** id do campo customizado (long)
        * **value:** valor do campo customizado (object - varia conforme tipagem do campo)
        * **type:** [tipo](https://github.com/Varejonline/api/wiki/Tipos-de-Campos-Customizados) do campo customizado (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/empresas?inicio=0&quantidade=3

```javascript
[
  {
      "id":1,
      "nome":"Empresa Exemplo",
      "documento":"12.123.123/0001-12",
      "ativa": true,
      "idTerceiro": 12
  },
  {
      "id": 2,
      "nome": "Varejonline LTDA",
      "documento":"19.100.999/0001-12",
      "ativa": false,
      "idTerceiro": 121
  }
]
```