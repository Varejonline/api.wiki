### URLs

> POST https://integrador.varejonline.com.br/apps/api/objetivo-comercial

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **ativo:** indica se o objetivo está ativo ou não (boolean)
* **nome:** nome do objetivo (string)

### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id do produto gerado.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos](https://github.com/Varejonline/api/wiki/Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/objetivo-comercial

```javascript
{
    "nome": "Renovação de estoque"
}
```