Terceiros são quaisquer pessoas físicas ou jurídicas cadastradas no sistema. Estão neste grupo os clientes, funcionários, fornecedores e todas pessoas com as quais a empresa tem relação.

### URL

> PUT https://integrador.varejonline.com.br/apps/api/terceiros/:id_terceiro

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **nome:** nome do terceiro (string) _(obrigatório)_
* **nomeFantasia:** nome fantasia da empresa, utilizado apenas para pessoa jurídica (string) _(obrigatório)_
* **padraoNome:** informar "NOME_FANTASIA" ou "RAZAO_SOCIAL" para indicar ao sistema qual nome convencionar na apresentação em tela (string)
* **documento:** cpf ou cnpj do terceiro formatado (string) _(obrigatório)_
* **emails:** lista de emails do terceiro (string)
* **rg:** número do RG do terceiro. Apenas para terceiro com documento de Pessoa Física (string)
* **dataNascimento** data de nascimento do terceiro quando Pessoa Física (dd-mm-aaaa)
* **ie:** número da Inscrição Estadual do terceiro. Apenas para terceiro com documento de Pessoa Jurídica (string)
* **entidadeCadastro:** id da [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) de cadastro do terceiro(long)
* **ativo:** indica se o terceiro está ativo ou não (boolean) (caso não informado assume valor "true")
* **enderecos:** lista de endereços do terceiro, contendo:
   * **tipo:** tipo do logradouro (string). Exemplos: RUA, AVENIDA, RODOVIA. [Veja a lista completa](Tipos-de-Logradouro)
   * **logradouro:** nome do logradouro (string)
   * **numero:** número do endereco (string)
   * **bairro:** bairro do endereco (string)
   * **cep:** CEP do endereco sem máscara (string)
   * **codigoIBGECidade:** código do IBGE da cidade (string) (Não incluir o atributo quando seu conteúdo for vazio)
   * **tipoEndereco:** [Tipo do Endereço](https://github.com/Varejonline/api/wiki/Tipos-de-endereço) (string).
   * **uf:** sigla em caixa alta da UF do endereço (string) (Se estrangeiro enviar "EX")
   * **pais:** [País do Endereço](https://github.com/Varejonline/api/wiki/Paises) (string).
* **telefones:** lista de telefones do terceiro, contendo:
   * **ddd:** Código do DDD (string)
   * **ddi:** Código do DDI (string)
   * **numero:** Número do telefone (string)
   * **ramal:** Número do ramal (string)
   * **tipoTelefone:** CELULAR, RESIDENCIAL, COMERCIAL, RECADO (string)
* **classes:** lista de [classes](https://github.com/Varejonline/api/wiki/Classes-de-Terceiro) às quais o terceiro pertence.
* **categoria:** Define a categorização do terceiro no Varejonline (string)
* **autorizaReceberEmail:** Opt-in do terceiro autorizando ou não a comunicação por email (boolean)
* **autorizaReceberSms:** Opt-in do terceiro autorizando ou não a comunicação por sms (boolean)
* **limiteCredito:** Define os valores de limite de crédito para o terceiro (objeto complexo).
  * **valorTotal:** limite de crédito total (long)
  * **valorMensal:** limite de crédito mensal (long)
  * **valorRenda:** valor da renda do terceiro (long)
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
* **marcas:** lista de marcas do terceiro, contendo:
  * **autorizaReceberSms:** limite de crédito total (long)
  * **autorizaReceberEmail:** limite de crédito total (long)
  * **autorizaReceberWhatsapp:** limite de crédito total (long)
  * **marca:** informações da marca
    * **id:** id da marca (long)
    * **nome:** nome da marca (long)

_Sucesso:_
* HTTP STATUS 201 – CREATED
* Body:
```javascript
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operação realizada com sucesso."
}
```

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
```javascript
{
      "idRecurso": 0,
      "codigoMensagem": 1,
      "mensagem": "Terceiro com documento inválido"
}
```

### Exemplo

> PUT https://integrador.varejonline.com.br/apps/api/terceiros/:id_terceiro

'Content-Type'='application/json'

```javascript
{
   "nome":"Nome do terceiro",
   "documento":"023.168.132-00",
   "emails":[
      "terceiro.teste@gmail.com",
      "terceiro.teste@hotmail.com"
   ],
   "rg":"42.943.412-1",
   "dataNascimento":"11-08-1980",
   "enderecos":[
      {
         "tipo":"AVENIDA",
         "logradouro":"9 de Julho",
         "numero":"900",
         "bairro":"CENTRO",
         "cep":"12000111",
         "uf":"SP",
         "codigoIBGECidade":"3554102",
         "tipoEndereco":"ENDERECO_CORRESPONDENCIA"
      },
      {
         "tipo":"RUA",
         "logradouro":"15 de Novembro",
         "numero":"1020",
         "bairro":"JD. MARIA",
         "cep":"12600123",
         "uf":"SP",
         "codigoIBGECidade":"3554102",
         "tipoEndereco":"ENDERECO_SEDE"
      }
   ],
   "telefones":[
      {
         "ddi":"55",
         "ddd":"12",
         "numero":"12341234",
         "tipoTelefone":"RESIDENCIAL" 
      },
      {
         "ddi":"0",
         "ddd":"31",
         "numero":"12340000",
         "ramal":"1234",
         "tipoTelefone":"CELULAR" 
      }
   ],
   "classes":[
      "SOCIO_PROPRIETARIO",
      "FUNCIONARIO"
   ],
   "categoria": "CLIENTES VIP",
   "autorizaReceberEmail": false,
   "autorizaReceberSms": true,
   "marcas": [
        {
            "autorizaReceberSms": false,
            "autorizaReceberEmail": false,
            "autorizaReceberWhatsapp": true,
            "marca": {
                "id": 283,
                "nome": "TESTE"
            }
        },
        {
            "autorizaReceberSms": true,
            "autorizaReceberEmail": false,
            "autorizaReceberWhatsapp": false,
            "marca": {
                "id": 0,
                "nome": "SEM MARCA"
            }
        }
   ]
}
```