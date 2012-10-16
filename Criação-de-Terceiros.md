###Endereços 
POST https://www.vpsa.com.br/apps/api/terceiros/

###Parâmetros
Para a criação de um terceiro, as seguintes informações devem ser enviadas em um JSON:
* **nome:** nome do terceiro (string)
* **documento:** cpf ou cnpj do terceiro formatado (string)
* **emails:** lista de emails do terceiro (string)
* **enderecos:** lista de endereços do terceiro, contendo:

 * **tipo:** tipo do logradouro (string). Valores possíveis: OUTROS, AEROPORTO, ALAMEDA, AREA, AVENIDA, CAMPO, CHACARA, COLONIA, CONDOMINIO, CONJUNTO, DISTRITO, ESPLANADA, ESTACAO, ESTRADA, FAVELA, FAZENDA, FEIRA, JARDIM, LADEIRA, LAGO, LAGOA, LARGO, LOTEAMENTO, MORRO, NUCLEO, PARQUE, PASSARELA, PATIO, PRACA, QUADRA, RECANTO, RESIDENCIAL, RODOVIA, RUA, SETOR, SITIO, TRAVESSA, TRECHO, TREVO, VALE, VEREDA, VIA, VIADUTO, VIELA e VILA.
 * **logradouro:** nome do logradouro (string)
 * **numero:** número do endereco (string)
 * **bairro:** bairro do endereco (string)
 * **cep:** CEP do endereco (string)
 * **codigoIBGECidade:** código do IBGE da cidade do endereco (string). Colocar Link para tabela do IBGE.

* **telefones:** lista de telefones do terceiro, contendo:

 * **ddd:** Código do DDD (string)
 * **ddi:** Código do DDI (string)
 * **numero:** Número do telefone (string)
 * **ramal:** Número do ramal (string)

* **classes:** lista de classes às quais o terceiro pertence (string). As classes existentes são: CLIENTE, COOPERADO, ACIONISTA, FORNECEDOR, FUNCIONARIO, OUTROS, PRESTADOR_SERVICO, SOCIO_PROPRIETARIO e TECNICO.

###Retorno
Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id do terceiro gerado

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo de uso 
POST https://www.vpsa.com.br/apps/api/terceiros

'Content-Type'='application/json'
<pre>
{
   "nome":"Nome do terceiro",
   "documento":"023.168.132-00"
}
</pre>

<pre>
{
   "nome":"Nome do terceiro",
   "documento":"023.168.132-00",
   "emails":[
      "terceiro.teste@gmail.com",
      "terceiro.teste@hotmail.com"
   ],
   "enderecos":[
      {
         "tipo":"AVENIDA",
         "logradouro":"9 de Julho",
         "numero":"900",
         "bairro":"CENTRO",
         "cep":"12000111",
         "codigoIBGECidade":"3554102"
      },
      {
         "tipo":"RUA",
         "logradouro":"15 de Novembro",
         "numero":"1020",
         "bairro":"JD. MARIA",
         "cep":"12600123",
         "codigoIBGECidade":"3554102"
      }
   ],
   "telefones":[
      {
         "ddi":"55",
         "ddd":"12",
         "numero":"12341234"
      },
      {
         "ddi":"0",
         "ddd":"31",
         "numero":"12340000",
         "ramal":"1234"
      }
   ],
   "classes":[
      "SOCIO_PROPRIETARIO",
      "FUNCIONARIO"
   ]
}
</pre>