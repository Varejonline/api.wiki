### URLs

POST https://www.vpsa.com.br/apps/api/produtos

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **descricao:** descrição do produto (string) OBRIGATORIO 
* **idCategoria:** categoria à qual o produto pertence (long) OBRIGATORIO 
* **classificacao:** classificacao do produto, podendo assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string)  OBRIGATORIO 
* **origem:** de 0 a 7 (inteiro) OBRIGATORIO 
* **metodoControle:** ESTOCAVEL, NAO_ESTOCAVEL, LOTE, SERIE (String) OBRIGATORIO 
* **unidade:** nome da unidade principal da categoria produto, podendo assumir um dos seguintes valores:UNIDADE,LITRO,PECA,CAIXA,METRO,METRO_QUADRADO,METRO_CUBICO,CENTIMETRO,QUILOGRAMA,PACOTE,ROLO,TONELADA (string) OBRIGATORIO
* **custoReferencial:** valor referencial de custo do produto (decimal) OPCIONAL
* **codigoNcm:** código ncm da mercadoria é obrigatório e tem que ter 2 ou 8 dígitos,string "numérica", que permite zeros a esquerda. (String)
Caso a o produto seja  INDUSTRIALIZACAO_PROPRIA ou COMERCIALIZACAO_REVENDA, os campos abaixo podem ser preenchidos. 
Caso não seja, deve ser retornado um erro caso eles sejam preenchidos com valores diferente de 0. 

* **descontoMaximo:** porcentagem máxima de desconto que pode ser oferecida na venda do produto (decimal) OPCIONAL
* **comissao:** comissão percentual recebida pelo representante na venda do produto (decimal) OPCIONAL
* **preco:** preço padrão do produto (decimal) OPCIONAL
* **codigoBarras:** código de barras do produto (string)
* **idsFornecedores:** lista com os ids dos terceiros que são fornecedores do produto  (lista - long) OPCIONAL
* **especificacao:** especificação do produto (string) OPCIONAL
* **codigoBarras:** código de barras do produto (string) OPCIONAL
* **codigoInterno:** código interno do produto na empresa (string) OPCIONAL
* **estoqueMaximo:** quantidade máxima de estoque produto (decimal) OPCIONAL
* **estoqueMinimo:** quantidade mínima de estoque do produto (decimal) OPCIONAL
* **idGrade:** id da grade que deseja ser aplicao ao produto (long) OPCIONAL
* **idProdutoBaseGrade:** id do produto que está sendo usado como base para criação deste produto através da grade (long)
* **atributosGrade:** combinação de atributos da grade que geraram este produto.
 * **nome:** nome do atributo da grade (string)
 * **valor:** valor do atributo para este produto (string)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da categoria gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/produtos

<pre>
   {
      "id":241,
      "idFornecedores": [55,90,102],
      "descricao":"GRANOLA 20G",
      "especificacao":"GRANOLA 20G SACHE",
      "metodoControle":"ESTOCAVEL",
      "codigoNcm": "2313.23.23",	
      "origem":0,
      "codigoBarras":"6445662344598",
      "codigoInterno":"12322",
      "unidade":"UNIDADE",
      "idCategoria":273,
      "classificacao":"CONSUMO",
      "custoReferencial":30,
      "preco":65,
      "descontoMaximo":10.0,
      "comissao":0,
      "margemLucro":30.0,
      "estoqueMaximo":700,
      "estoqueMinimo":100
   }
ou
   {
      "id":242,
      "idFornecedores": [10],
      "descricao":"CAMISETA",
      "especificacao":"CAMISETA",
      "metodoControle":"ESTOCAVEL",
      "codigoNcm": "2313.23.23",	
      "origem":0,
      "codigoBarras":"6465464654567",
      "codigoInterno":"12002",
      "unidade":"UNIDADE",
      "idCategoria":273,
      "classificacao":"REVENDA",
      "custoReferencial":28.20,
      "preco":40.50,
      "descontoMaximo":0,
      "comissao":5.0,
      "margemLucro":60.0,
      "estoqueMaximo":100,
      "estoqueMinimo":10,
      "idGrade":289,
      "idProdutoBaseGrade":26085,
      "atributosGrade":[
         {
            "nome":"COR",
            "valor":"AZUL"
         },
         {
            "nome":"TAMANHO",
            "valor":"P"
         }
      ]
   }
</pre>