### URLs

POST https://www.vpsa.com.br/apps/api/tabelas-preco

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **nome:** Nome da tabela de preço
* **idsEntidades:** Entidades da tabela de preço
* **disponivel:** Informa se a tabela estará disponível. Ex.: 0 para indisponível e 1 para disponível.
* **idsClassificacoesClientes:** Classificações da tabela de preço
* **permanente:** Informa se é uma tabela permanente. Ex.: 0 para não permanente e 1 para permanente.
* **inicio:** Início da vigência da tabela. Ex.: 01/01/2015 13:00:00
* **fim:** Fim da vigência da tabela. Ex.: 10/06/2015 11:00:00

### Retorno

Retorna o id da nova tabela de preço.

### Exemplo

POST https://www.vpsa.com.br/apps/api/tabelas-preco

<pre>
   {
      "nome": [55,90,102],
      "idsEntidades":[9,5],
      "disponivel":"1",
      "idsClassificacoesClientes":[1,2],
      "permanente": "0",	
      "inicio":"01/01/2015 13:00:00",
      "fim":"10/06/2015 11:00:00"
   }

</pre>

<pre>
   {
      "idFornecedores": [10],
      "descricao":"CAMISETA",
      "especificacao":"CAMISETA",
      "metodoControle":"ESTOCAVEL",
      "codigoNcm": "2313.23.23",	
      "origem":3,
      "fci":"B01F70AF-10BF-4B1F-848C-65FF57F616FE",
      "codigoBarras":"6465464654567",
      "codigoInterno":"12002",
      "codigoReferenciaBase":"40.165.41.179.0002",
      "unidade":"UNIDADE",
      "idCategoria":273,
      "classificacao":"REVENDA",
      "custoReferencial":28.20,
      "preco":40.50,
      "descontoMaximo":0,
      "comissao":5.0,
      "estoqueMaximo":100,
      "estoqueMinimo":10,
      "idGrade":289,
      "idProdutoBaseGrade":26085,
      "ativo":true,
      "referenciaBase":[1,10,20],
      "atributosGrade":[
         {
            "nome":"COR",
            "valor":"AZUL"
         },
         {
            "nome":"TAMANHO",
            "valor":"P"
         }
      ],
      "valorAtributos":[
         {
            "nome":"COR",
            "valor":"AZUL",
            "codigo":"123"
         },
         {
            "nome":"TAMANHO",
            "valor":"P",
            "codigo":"456"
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
      "codigoMensagem": 10,
      "mensagem": "Produto sem descrição"
}
</pre>