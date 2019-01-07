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
* **permanente:** Indica se a tabela é permanente ou possui vigência (Boolean)
* **promocao:** Indica se a tabela é promocional ou não (Boolean)
* **peso:** indica o peso para que a tabela seja aplicada, quando não informado, é usado o seguinte critério:
    * Tabela padrão: Peso 0
    * Tabela permanente não promocional sem classificação de cliente: Peso 1
    * Tabela permanente não promocional com classificação de cliente: Peso 2
    * Tabela com vigência não promocional sem classificação de cliente: Peso 3
    * Tabela com vigência não promocional com classificação de cliente: Peso 4
    * Tabela permanente promocional sem classificação de cliente: Peso 5
    * Tabela permanente promocional com classificação de cliente: Peso 6
    * Tabela com vigência promocional sem classificação de cliente: Peso 7
    * Tabela com vigência promocional com classificação de cliente: Peso 8

    * O maior peso define o preço que será aplicado na venda do item.
    * Deve ser informado um valor maior que 8 para que o peso informado tenha efeito.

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
      "promocao": true,		
      "peso": 200,	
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