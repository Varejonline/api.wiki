### Descrição

Terceiros são quaisquer pessoas físicas ou jurídicas cadastradas no sistema. Estão neste grupo os clientes, funcionários, fornecedores e todas pessoas com as quais a empresa tem relação.

### URLs

> GET https://integrador.varejonline.com.br/apps/api/terceiros

> GET https://integrador.varejonline.com.br/apps/api/terceiros/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **classes:** lista de [classes](https://github.com/Varejonline/api/wiki/Classes-de-Terceiro) de terceiro desejadas, separadas por vírgula.
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **documento:** [Veja este Filtro](https://github.com/Varejonline/api/wiki/Filtro-documento)
* **orderBy:** Tipo da ordenação de resultados desejada (string)
  * **id**  ordenação crescente pelo id dos registros (Valor padrão caso não informado)
  * **dataAlteracao** ordenação crescente pela data de alteração dos registros
  * **dataCriacao** ordenação crescente pela data de criação dos registros
  * **documentoTerceiro** ordenação crescente pelo documento CPF ou CNPJ do terceiro
  * **nome** ordenação crescente pelo nome do terceiro
* **[integrados](https://github.com/Varejonline/api/wiki/Controle-de-registros-integrados):** Filtro de controle de integração de registros (boolean)
  * **1** retorna apenas registros já marcados como coletados pelo integrador
  * **0** retorna apenas registros não marcados como coletados pelo integrador
* **[integrador](https://github.com/Varejonline/api/wiki/Controle-de-registros-integrados):** Nome utilizado pelo integrador para registrar o registro como integrado (String)

### Retorno

* **id**: id do terceiro (long)
* **ativo:** indica se o terceiro está ativo ou não (boolean)
* **dataAlteração:** última data de alteração do terceiro, no formato dd-mm-aaaa hh:mi:ss 
* **nome:** nome do terceiro Pessoa Física ou Razão Social da Pessoa Jurídica (string)
* **nomeFantasia:** nome fantasia do terceiro. Retornado apenas para terceiros Pessoa Jurídica (string)
* **documento:** cpf ou cnpj do terceiro formatado (string)
* **entidadeCadastro:** [Entidade](https://github.com/Varejonline/api/wiki/GET-entidades) na qual o terceiro foi cadastrado (long)
* **emails:** lista de emails do terceiro (string)
* **rg:** número do RG do terceiro. Retornado apenas para terceiros Pessoa Física, se existir (string)
* **tipoPessoa:** Define se a Pessoa é Física (PF), Jurídica (PJ), Física Estrangeiro (PF_ESTRANGEIRO) ou Jurídica Estrangeiro (PJ_ESTRANGEIRO)
* **dataNascimento:** data de nascimento do terceiro. Retornado apenas para terceiros Pessoa Fisica, no formato dd-mm-aaaa hh:mi:ss.
* **ie:** número da Inscrição Estadual do terceiro. Retornado apenas para terceiros Pessoa Jurídica, se existir (string)
* **enderecos:** lista de endereços do terceiro, contendo:
  * **tipo:** tipo do logradouro (string). Exemplos: RUA, AVENIDA, RODOVIA. [Veja a lista completa](Tipos-de-Logradouro)
  * **logradouro:** logradouro do endereço (string)
  * **numero:** número do endereço (string)
  * **complemento:** complemento do endereço (string)
  * **bairro:** bairro do endereço (string)
  * **cep:** CEP do endereço (string)
  * **cidade:** cidade do endereço (string)
  * **siglaEstado:** UF do endereço (string)
  * **pais:** [País do Endereço](https://github.com/Varejonline/api/wiki/Paises) (string).
  * **tipoEndereco:** [Tipo do Endereço](https://github.com/Varejonline/api/wiki/Tipos-de-endereço) (string)
  * **codigoIBGECidade:** Código da cidade conforme tabela IBGE (String).
* **telefones:** lista de telefones do terceiro, contendo:
  * **ddd:** Código do DDD (integer)
  * **ddi:** Código do DDI (integer)
  * **numero:** Número do telefone (string)
  * **ramal:** Número do ramal (string)
  * **tipoTelefone:** Opções: CELULAR, RESIDENCIAL, COMERCIAL, RECADO (string)
* **classes:** lista de [classes](https://github.com/Varejonline/api/wiki/Classes-de-Terceiro) às quais o terceiro pertence. 
* **categoria:** Define a categorização do terceiro no Varejonline (string)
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
* **origem:** origem da venda (ECOMMERCE, MARKETPLACE, LOJA_FISICA) (string)
* **tipo:** tipo da venda (NORMAL, SHIP_FROM_STORE, CLICK_COLLECT) (string)
* **statusVenda:** status da venda (PENDENTE, RECUSADO, CANCELADO, PREPARACAO, AGUARDANDO_ENTREGA, FINALIZADO) (string)
* **intermediador:** intermediador da venda (informar id ou documento)
  * **id:** id do [intermediador](https://github.com/Varejonline/api/wiki/GET-terceiros) (long)
  * **documento:** documento do intermediador (string)
* **transporte:** dados de transporte
  * **modalidade:** modalidade do transporte (EMITENTE, DESTINATARIO_REMETENTE, TERCEIRO, PROPRIO_REMETENTE, PROPRIO_DESTINATARIO)
  * **transportador:**
    * **id:** id do [transportador](https://github.com/Varejonline/api/wiki/GET-terceiros) (long)
    * **documento:** documento do transportador (string)
  * **codigoANTT:** Código ANTT do transporte (string)
  * **placaVeiculo:** Placa do veiculo de transporte (string)
  * **estadoVeiculo:** Sigla do estado do veiculo de transporte (string)
  * **especie:** espécie do volume transportado
  * **marca:** marca do volume transportado (decimal)
  * **numero:** número do volume transportado (decimal)
  * **pesoBruto:** peso bruto transportado (decimal)
  * **pesoLiquido:** peso líquido transportado  (decimal)
* **enderecoEntrega:** dados do endereço de entrega
   * **logradouro:** nome do logradouro (string)
   * **numero:** número do endereço (string)
   * **bairro:** bairro do endereço (string)
   * **complemento:** complemento do endereço (string)
   * **cep:** CEP do endereço sem máscara (string)
   * **cidade:** Nome da cidade (string)
   * **uf:** Sigla do estado (string)
   * **receptorEntrega:** Nome da pessoa que receberá a entrega (string)
   * **receptorEntregaDocumento:** Documento da pessoa que receberá a entrega (string)
### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/terceiros?classes=PRESTADOR_SERVICO,CLIENTE

```javascript
[
   {
      "id":1,
      "ativo":true,
      "dataAlteração":"21-01-2013 15:28:05",
      "nome":"Empresa Exemplo",
      "nomeFantasia":"Nome Fantasia da Empresa"
      "documento":"12.123.123/0001-12",
      "tipoPessoa":"PJ",
      "entidadeCadastro":1,
      "emails":[
         "contato@empresaexemplo.com.br",
         "comercial@empresaexemplo.com.br"
      ],
      "ie":"493.656.191.721",
      "enderecos":[
         {
            "tipo":"AVENIDA",
            "logradouro":"Lineu de Moura",
            "numero":"900",
            "complemento":"Sala 45",
            "bairro":"Chácara Condomínio Eucaliptos",
            "cep":"32600134",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil",
            "tipoEndereco":"ENDERECO_CORRESPONDENCIA",
            "codigoIBGECidade":"3554102"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"99998888",
            "ramal":"1002",
            "tipoTelefone":"CELULAR"           
         }
      ],
      "classes":[
         "PRESTADOR_SERVICO"
      ],
      "categoria":"PADRÃO"
   },
   {
      "id":2,
      "ativo":true,
      "nome":"Cliente Exemplo",
      "documento":"123.123.123-12",
      "tipoPessoa":"PF",
      "entidadeCadastro":1,
      "emails":[
         "cliente@exemplo.com.br",
         "clienteexemplo@teste.com.br"
      ],
      "rg":"91.122.534-1",
      "dataNascimento":"12-08-1980 00:00:00",
      "enderecos":[
         {
            "tipo":"AVENIDA",
            "logradouro":"São João",
            "numero":"2045",
            "complemento":"Apto 203",
            "bairro":"Jardim Colinas",
            "cep":"32600134",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil",
            "tipoEndereco":"ENDERECO_CORRESPONDENCIA",
            "codigoIBGECidade":"3554102"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"88888888",
            "ramal":"1002",
            "tipoTelefone":"CELULAR" 
         }
      ],
      "classes":[
         "CLIENTE",
         "OUTROS"
      ],
      "categoria":"PADRÃO",
      "camposCustomizados": {
        "id": 3702,
        "valoresPrimitivo": [],
        "valoresLista": [
            {
                "valoresPrimitivo": [],
                "valoresComposicao": [
                    {
                        "id": 27,
                        "valores": [
                            {
                                "value": "BOB",
                                "id": 21,
                                "type": "TEXTO"
                            },
                            {
                                "value": "24/05/2018 00:00:00",
                                "id": 23,
                                "type": "DATA"
                            },
                            {
                                "value": "M",
                                "id": 22,
                                "type": "OPCIONAL"
                            },
                            {
                                "value": "SHIH TZU",
                                "id": 25,
                                "type": "OPCIONAL"
                            },
                            {
                                "value": "CAES",
                                "id": 24,
                                "type": "OPCIONAL"
                            },
                            {
                                "value": "GRANDE",
                                "id": 26,
                                "type": "OPCIONAL"
                            }
                        ]
                    }
                ],
                "campoId": 28
            }
        ],
        "valoresComposicao": []
      }
   },
    "statusVenda": "FINALIZADO",
    "origem": "MARKETPLACE",
    "tipo": "NORMAL",
    "enderecoEntrega": {
        "logradouro": "Rua iririu",
        "numero": "1777",
        "complemento": "Em cima do bradesco",
        "bairro": "Iririu",
        "cep": "89227-000",
        "cidade": "Joinville",
        "uf": "SC",
        "receptorEntrega": "Maria",
        "receptorEntregaDocumento": "000.000.000-00"
    },
    "intermediador": {
        "id": 1,
        "documento": "00.000.000/0001-00"
    },
    "transporte": {
        "modalidade": "EMITENTE",
        "transportador": {
            "id": 1,
            "documento": "00.000.000/0001-00"
        },
        "codigoANTT": "ABC1777",
        "placaVeiculo": "AFE8B87",
        "estadoVeiculo": "SC",
        "quantidade": "2",
        "especie": "CAIXA",
        "marca": "ASD",
        "numero": "23",
        "pesoBruto": 50,
        "pesoLiquido": 40
    }
]
```

### URL de controle de registro integrado

> POST https://integrador.varejonline.com.br/apps/api/terceiros/registro/integracao/{integrador}

Onde {integrador} deve ser substituído pelo nome de integrador utilizado no controle de registros integrados

No corpo da mensagem, enviar um array com os ids a serem marcados como integrados pelo integrador: 

```javascript
{
    "objectIds": [
        1,
        2,
        ....
    ]
}