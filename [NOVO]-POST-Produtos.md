### URLs

POST https://www.vpsa.com.br/apps/api/produtos

### Parâmetros
Envie um JSON no corpo da requisição, contendo:

* **descricao:** descrição do produto (string) _(obrigatório)_
* **idCategoria:** id da categoria à qual o produto pertence (long) _(obrigatório)_
* **classificacao:** classificação que indica a finalidade para a qual o produto será utilizado. Pode assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string) _(obrigatório)_
* **origem:** número de 0 a 8 que representa a origem a ser sugerida aos produtos da categoria, segundo a tabela da receita federal (long) _(obrigatório)_ [veja a lista de Origens] (Origens-de-Mercadoria) 
* **fci:**  número de controle da Ficha de Conteúdo de Importação, utilizado para origens 3, 5 e 8. (string)
* **metodoControle:** ESTOCAVEL, NAO_ESTOCAVEL, LOTE, SERIE (string) _(obrigatório)_
* **unidade:** sigla da unidade de medida utilizada pelo produto, por exemplo "UN" ou "KG" (string) _(obrigatório)_
* **custoReferencial:** valor referencial de qual é o custo do produto (decimal) _(obrigatório)_
* **codigoNcm:** código ncm da mercadoria de acordo com a tabela da receita federal.(String) _(obrigatório)_
* **idsFornecedores:** lista com os ids dos terceiros que são fornecedores do produto  (lista - long) _(opcional)_
* **especificacao:** texto contendo uma especificação para o produto (string) _(opcional)_
* **codigoBarras:** código de barras do produto (string) _(opcional)_
* **codigoInterno:** código interno do produto na empresa (string) _(opcional)_
* **codigoReferenciaBase:** código referencia base do produto na empresa utilizado quando configuração de sku for manual (string) _(opcional)_
* **estoqueMaximo:** quantidade máxima de estoque produto (decimal) _(opcional)_
* **estoqueMinimo:** quantidade mínima de estoque do produto (decimal) _(opcional)_
* **idGrade:** id da grade que deseja ser aplicao ao produto (long) _(opcional)_
* **idProdutoBaseGrade:** id do produto que está sendo usado como base para criação deste produto através da grade (long) _(opcional)_
* **atributosGrade:** combinação de atributos da grade que geraram este produto. _(opcional)_
 * **nome:** nome do atributo da grade (string)
 * **valor:** valor do atributo para este produto (string)
* **valorAtributos:** combinação de atributos da grade que geraram este produto.
 * **nome:** nome do atributo da grade (string)
 * **valor:** valor do atributo para este produto (string)
 * **codigo:** código do valor do atributo (string)

Quando o idProdutoBaseGrade não for enviado, será considerado a criação de um produto base, caso este seja enviado, poderá ser escolhido utilizar esta api da maneira antiga ou utilizar a nova implementação. Se for escolhido a nova implementação deveram ser enviado os dados referentes ao novo atributo: 'valorAtributos'. Com esta nova abordagem, a criação do produto irá gerar sua respectiva grade. 

Caso a classificação do produto seja INDUSTRIALIZACAO_PROPRIA ou COMERCIALIZACAO_REVENDA, os campos abaixo podem ser preenchidos. 
Caso não seja, os mesmos não devem ser preenchidos com qualquer valor diferente de zero. 

* **descontoMaximo:** porcentagem máxima de desconto que pode ser oferecida na venda do produto (decimal) _(opcional)_
* **comissao:** comissão percentual recebida pelo representante na venda do produto (decimal) OPCIONAL
* **preco:** preço padrão do produto (decimal) OPCIONAL
* **ativo:** indica se o produto está ativo ou não (boolean) (caso não informado assume valor "true")
* **referenciaBase:** lista de ids de categorias que compõem a referência base do produto, deve ser preenchido utilizando categorias relacionadas de níveis diferentes (long) _(opcional)_

### Retorno

Retorna um Json com informações do resultado da operação realizada, contendo:
 * **idRecurso:** id do produto gerado.
 * **codigoMensagem:** Código de identificação da operação realizada. [veja a lista de Códigos] (Retorno-API)
 * **mensagem:** Mensagem da operação realizada

### Exemplo

POST https://www.vpsa.com.br/apps/api/produtos

<pre>
   {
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
      "estoqueMaximo":700,
      "estoqueMinimo":100,
      "ativo":true,
      "referenciaBase":[1,10,20]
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
            "valor":"AZUL"
         },
         {
            "nome":"TAMANHO",
            "valor":"P"
         }
      ],
      "atributos":[
      {
         "nome":"COLOR",
         "valores":[
            {
               "codigo":"1",
               "nome":"AZUL"
            },
            {
               "codigo":"2",
               "nome":"PRETO"
            },
            {
               "codigo":"3",
               "nome":"VERMELHO"
            }
         ]
      },
      {
         "nome":"SIZE",
         "valores":[
            {
               "codigo":"1",
               "nome":"S"
            },
            {
               "codigo":"2",
               "nome":"M"
            },
            {
               "codigo":"3",
               "nome":"L"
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
      "codigoMensagem": 10,
      "mensagem": "Produto sem descrição"
}
</pre>
