#### Changelog
19/10/2012:
* Campo "identificacao" mudou para "documento".
* Inclusão dos campos: "tipo", "numero" e "cep" no endereço.
* Inclusão do campo "ramal" no telefone.


### Endereços

GET https://www.vpsa.com.br/apps/api/terceiros

GET https://www.vpsa.com.br/apps/api/terceiros/{id}

### Parametros

* **id:** id do terceiro.

### Retorno
<pre>
[
   {
      "id":1,
      "nome":"Empresa Exemplo",
      "documento":"12.123.123/0001-12",
      "emails":[
         "contato@empresaexemplo.com.br",
         "comercial@empresaexemplo.com.br"
      ],
      "enderecos":[
         {
            "tipo":"AVENIDA",
            "logradouro":"Lineu de Moura",
            "numero":"900",
            "bairro":"Chácara Condomínio Eucaliptos",
            "cep":"32600134",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"99998888",
            "ramal":"1002"
         }
      ],
      "classes":[
         "PRESTADOR_SERVICO"
      ]
   },
   {
      "id":2,
      "nome":"Cliente Exemplo",
      "documento":"123.123.123-12",
      "emails":[
         "cliente@exemplo.com.br",
         "clienteexemplo@teste.com.br"
      ],
      "enderecos":[
         {
            "tipo":"AVENIDA",
            "logradouro":"São João",
            "numero":"2045",
            "bairro":"Jardim Colinas",
            "cep":"32600134",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"88888888",
            "ramal":"1002"
         }
      ],
      "classes":[
         "CLIENTE",
         "OUTROS"
      ]
   }
]
</pre>

* **id**: id do terceiro (long)
* **nome:** nome do terceiro (string)
* **documento:** cpf ou cnpj do terceiro formatado (string)
* **emails:** lista de emails do terceiro (string)
* **enderecos:** lista de endereços do terceiro, contendo:

 * **tipo:** tipo do logradouro (string). Exemplos: RUA, AVENIDA, RODOVIA. [Veja a lista completa](Tipos-de-Logradouro)
 * **logradouro:** logradouro do endereco (string)
 * **numero:** número do endereco (string)
 * **bairro:** bairro do endereco (string)
 * **cep:** CEP do endereco (string)
 * **cidade:** cidade do endereco (string)
 * **siglaEstado:** UF do endereco (string)
 * **pais:** país do endereco (string)

* **telefones:** lista de telefones do terceiro, contendo:

 * **ddd:** Código do DDD (integer)
 * **ddi:** Código do DDI (integer)
 * **numero:** Número do telefone (string)
 * **ramal:** Número do ramal (string)

* **classes:** lista de classes às quais o terceiro pertence. As classes existentes são: CLIENTE, COOPERADO, ACIONISTA, FORNECEDOR, FUNCIONARIO, OUTROS, PRESTADOR_SERVICO, SOCIO_PROPRIETARIO e TECNICO.

### Exemplo de uso

GET https://www.vpsa.com.br/apps/api/terceiros

GET https://www.vpsa.com.br/apps/api/terceiros/1