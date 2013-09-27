### URL

POST https://www.vpsa.com.br/apps/api/grades

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **nome:** nome da grade de produtos (string)
* **atributos:** lista de atributos da grade
 * **nome:** nome do atributo da grade (string)
 * **valores:** lista de valores possíveis para o atributo 
		* **codigo:** código informado do valor para o atributo (string)
		* **nome:** nome informado do valor para o atributo (string)

### Retorno
Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id da grade gerada.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos] (Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

POST https://www.vpsa.com.br/apps/api/grades

'Content-Type'='application/json'

<pre>
{
   "nome":"BLUSA",
   "atributos":[
      {
         "nome":"CORTE",
         "valores":[
            {
               "codigo":"1",
               "nome":"GOLA V"
            },
            {
               "codigo":"2",
               "nome":"GOLA U"
            }
         ]
      },
      {
         "nome":"TAMANHO",
         "valores":[
            {
               "codigo":"3",
               "nome":"P"
            },
            {
               "codigo":"4",
               "nome":"M"
            },
            {
               "codigo":"5",
               "nome":"G"
            }
         ]
      }
   ]
}
</pre>


### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 201 – CREATED
* Body:
<pre>
{
      "idRecurso": 1,
      "codigoMensagem": 0,
      "mensagem": "Operação realizada com sucesso."
}
</pre>

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
<pre>
{
      "idRecurso": 0,
      "codigoMensagem": 33,
      "mensagem": "Grade sem nome"
}
</pre>