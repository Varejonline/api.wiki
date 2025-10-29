### URLs

> GET https://integrador.varejonline.com.br/apps/api/objetivo-comercial

> GET https://integrador.varejonline.com.br/apps/api/objetivo-comercial/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)


### Retorno 

* **id:** id do objetivo (long)
* **ativo:** indica se o objetivo está ativo ou não (boolean)
* **nome:** nome do objetivo (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/objetivo-comercial

```javascript
[
	{
        	"id": 1,
        	"nome": "Experimentação de novo produto",
        	"ativo": true
	}
]
```