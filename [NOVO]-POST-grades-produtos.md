### URL

POST https://www.vpsa.com.br/apps/api/grades produtos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da grade de produtos (string)
* **atributos:** lista de atributos da grade
 * **nome:** nome do atributo da grade (string)
 * **valores:** lista de valores possíveis para o atributo (string)

### Retorno
Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id de identificação do recurso criado/atualizado
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos] (Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

POST https://www.vpsa.com.br/apps/api/grades produtos

'Content-Type'='application/json'

<pre>
   {
      "nome":"BLUSA",
      "atributos":[
         {
            "nome":"CORTE",
            "valores":["GOLA V", "GOLA U"]
         },
         {
            "nome":"TAMANHO",
            "valores":["P", "M", "G"]
         }
      ]
   }
</pre>


Exemplo de retorno:
<pre>
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operacao realizada com sucesso."
}
</pre>

_Sucesso:_
* HTTP STATUS 201 – CREATED
* Body:
<pre>
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operacao realizada com sucesso."
}
</pre>

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
<pre>
{
      "idRecurso": 0,
      "codigoMensagem": 42,
      "mensagem": "Grade sem nome"
}
</pre>
