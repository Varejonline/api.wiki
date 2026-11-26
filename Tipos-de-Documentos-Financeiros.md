Retorna Informações sobre os tipos de documentos cadastrados.

### URL

> GET https://integrador.varejonline.com.br/apps/api/tipos-documentos

> GET https://integrador.varejonline.com.br/apps/api/tipos-documentos/{id}

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

- **id:** id do tipo de documento (long)
- **nome:** nome do tipo de documento (string)
- **recebimento:** indica se o tipo de documento pode ser utilizado em recebimentos (boolean)
- **pagamento:** indica se o tipo de documento pode ser utilizado em pagamentos (boolean)
- **transferencia:** indica se o tipo de documento pode ser utilizado em transferências (boolean)
- **ativo:** indica se o tipo de documento está ativo (boolean)
- **numeracaoUnica:** indica se a numeração do documento deve ser única (boolean)
- **documentoPadrao:** indica se é um tipo de documento padrão do sistema (boolean)
- **dataCriacao:** data e hora de criação do registro (string)
- **dataAlteracao:** data e hora da última alteração do registro (string)
- **numeroObrigatorio:** indica se o preenchimento do número do documento é obrigatório (boolean)
- **documentoNumerico:** indica se o número do documento aceita apenas caracteres numéricos (boolean)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/tipos-documentos?alteradoApos=01-01-2023

```javascript
[
  {
      "id": 1000,
      "dataAlteracao": "16-01-2023 22:02:30",
      "dataCriacao": "16-01-2023 22:02:30",
      "nome": "PIX",
      "ativo": true,
      "recebimento": true,
      "documentoNumerico": false,
      "numeracaoUnica": false,
      "transferencia": true,
      "pagamento": true,
      "numeroObrigatorio": false,
      "documentoPadrao": false
  }
]
```