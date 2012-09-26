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
      "identificacao":"12.123.123/0001-12",
      "emails":[
         "contato@empresaexemplo.com.br",
         "comercial@empresaexemplo.com.br"
      ],
      "enderecos":[
         {
            "logradouro":"Avenida Lineu de Moura",
            "bairro":"Chácara Condomínio Eucaliptos",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"99999999"
         }
      ],
      "classes":[
         "PRESTADOR_SERVICO"
      ]
   },
   {
      "id":2,
      "nome":"Cliente Exemplo",
      "identificacao":"123.123.123-12",
      "emails":[
         "cliente@exemplo.com.br",
         "clienteexemplo@teste.com.br"
      ],
      "enderecos":[
         {
            "logradouro":"Av. São João",
            "bairro":"Jardim Colinas",
            "cidade":"São José dos Campos",
            "siglaEstado":"SP",
            "pais":"Brasil"
         }
      ],
      "telefones":[
         {
            "ddd":12,
            "ddi":55,
            "numero":"88888888"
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
* **identificacao:** cpf ou cnpj do terceiro formatado (string)
* **emails:** lista de emails do terceiro (string)
* **enderecos:** lista de endereços do terceiro, contendo:

 * **logradouro:** logradouro do endereco (string)
 * **bairro:** bairro do endereco (string)
 * **cidade:** cidade do endereco (string)
 * **siglaEstado:** UF do endereco (string)
 * **pais:** país do endereco (string)

* **telefones:** lista de telefones do terceiro, contendo:

 * **ddd:** Código do DDD (integer)
 * **ddi:** Código do DDI (integer)
 * **numero:** Número do telefone (string)

* **classes:** lista de classes às quais o terceiro pertence. As classes existentes são: CLIENTE, COOPERADO, ACIONISTA, FORNECEDOR, FUNCIONARIO, OUTROS, PRESTADOR_SERVICO, SOCIO_PROPRIETARIO e TECNICO.

### Exemplo de uso

GET https://www.vpsa.com.br/apps/api/terceiros

GET https://www.vpsa.com.br/apps/api/terceiros/1