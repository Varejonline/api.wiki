### URLs

> POST https://integrador.varejonline.com.br/apps/api/tabelas-preco

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **nome:** Nome da tabela de preço
* **idsEntidades:** [Entidade](https://github.com/Varejonline/api/wiki/GET-entidades) da tabela de preço
* **disponivel:** Informa se a tabela estará disponível. Ex.: false para indisponível e true para disponível.
* **idsClassificacoesClientes:** Classificações da tabela de preço
* **permanente:** Informa se é uma tabela permanente. Ex.: false para não permanente e true para permanente.
* **inicio:** Início da vigência da tabela. Ex.: 01/01/2015 13:00:00
* **fim:** Fim da vigência da tabela. Ex.: 10/06/2015 11:00:00

### Retorno

Retorna o id da nova tabela de preço.

### Exemplo

> POST https://integrador.varejonline.com.br/apps/api/tabelas-preco

```javascript
   {
      "nome": "Tabela Promocional",
      "idsEntidades":[9,5],
      "disponivel": true,
      "idsClassificacoesClientes":[1,2],
      "permanente": false,	
      "inicio":"01/01/2015 13:00:00",
      "fim":"10/06/2015 11:00:00"
   }

```

### Exemplo de retorno:

_Sucesso:_
* HTTP STATUS 200 – OK
* Body:
```javascript
1
```

_Requisição inválida:_
* HTTP STATUS 400 – BAD REQUEST
* Body: 
```javascript
{
      "idRecurso": 0,
      "codigoMensagem": 10,
      "mensagem": "Descrição do erro"
}
```