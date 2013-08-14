### URL

POST https://www.vpsa.com.br/apps/api/grades produtos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da grade de produtos (string)
* **atributos:** lista de atributos da grade
 * **nome:** nome do atributo da grade (string)
 * **valores:** lista de valores possíveis para o atributo (string)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body:

 * **idRecurso:** id de identificação do recurso
 * **codigoMensagem:** Código de identificação do resultado da operação
 * **mensagem:** Mensagem do resultado da operação

Exemplo de retorno com sucesso:

<pre>
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operacao realizada com sucesso."
}
</pre>

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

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