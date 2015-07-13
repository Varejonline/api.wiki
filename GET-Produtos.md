### URLs

GET https://www.vpsa.com.br/apps/api/produtos

GET https://www.vpsa.com.br/apps/api/produtos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] ([NOVO] Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] ([NOVO] Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **categoria:** id da categoria de produto [veja a API de categorias de produto] (GET-categorias-produto)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)
* **produtoBase:** Retorna os produtos que utilizam esse id de produto base.
* **descricao:** Retorna os produtos contém essa String na descrição.
* **codigoBarras:** Retorna o produto que utiliza esse Código de Barras.
* **codigoInterno:** Retorna o produto que utiliza esse Código Interno.
* **codigoSistema:** Retorna o produto que utiliza esse Código de Sistema (codigoReferenciaBase do GET de Produtos)

###Retorno 

* **id:** id do produto (long)
* **ativo:** indica se o produto está ativo ou não (boolean)
* **dataAlteracao:** última data de alteração do produto, no formato dd-mm-aaaa hh:mi:ss (string)
* **dataCriacao:** data em que o produto foi criado no sistema, no formato dd-mm-aaaa hh:mi:ss (string)
* **idsFornecedores:** lista com os ids dos terceiros que são fornecedores do produto.
* **idFabricante:** lista com os id dos terceiros que fabrica o produto, se existir (long)
* **descricao:** descrição do produto, contendo nome e sigla da unidade (string)
* **especificacao:** especificação do produto (string)
* **peso:** peso do produto (decimal)
* **codigoBarras:** código de barras do produto (string)
* **codigoInterno:** código interno do produto na empresa (string)
* **codigoSistema:** código do sistema gerado automaticamente para o produto (string)
* **codigoReferenciaBase:** código do sistema gerado automaticamente para o produto (string)
* **codigoSKU:** código SKU do produto(string)
* **unidade:** sigla da unidade de venda do produto (string)
* **categoria:** descrição da categoria à qual o produto pertence, contendo id e nome da categoria (string)
* **classificacao:** classificacao do produto, que indica a finalidade para a qual o produto será utilizado. Pode assumir um dos seguintes valores: PRODUCAO_PROPRIA, REVENDA, ATIVO_IMOBILIZADO, CONSUMO, SERVICO_ISS, SERVICO_ICMS, INSUMO (string)
* **origem:** número de 0 a 8 que representa a origem do produto segundo a receita federal (long) [veja a lista de Origens] (Origens-de-Mercadoria)
* **fci:**  número de controle da Ficha de Conteúdo de Importação. (string)
* **codigoNcm:** código do NCM( Nomenclature Comum Mercosul) que identifica a natureza do produto (string)
* **metodoControle:** método de controle de estoque do produto, podendo assumir um dos seguintes valores: ESTOCAVEL, LOTE, SERIE, NAO_ESTOCAVEL (string)
* **permiteVenda:** indica se o produto pode ser vendido através da API de pedidos. Esta regra está relacionada à classificação do produto (boolean)
* **custoReferencial:** valor referencial de custo do produto (decimal). _**Este campo está depreciado e será removido em breve.**_
* **listPrecoCusto:** Lista de preço de Custo por Entidade.
 * **entidade:** id da entidade (long)
 * **precoCusto:** custo do produto para a entidade (decimal)
* **preco:** preço padrão do produto (decimal)
* **descontoMaximo:** porcentagem máxima de desconto que pode ser oferecida na venda do produto (decimal)
* **comissao:** comissão percentual recebida pelo representante na venda do produto (decimal)
* **margemLucro:** margem percentual de lucro obtida na venda do produto (decimal)
* **estoqueMaximo:** quantidade máxima de estoque produto (decimal)
* **estoqueMinimo:** quantidade mínima de estoque do produto (decimal)
* **quantidadeEmEstoque:** soma da quantidade atual em estoque do produto para as entidades informadas (decimal). _**Este campo está depreciado e será removido em breve. Para consultar o saldo de produtos, utilize a API [GET Saldos Mercadorias](GET-saldos-mercadorias).**_
* **valorTotalEmEstoque:** soma do valor total dos produtos em estoque para as entidades informadas (decimal)
_**Este campo está depreciado e será removido em breve. Para consultar o valor em estoque, utilize a API [GET Saldos Mercadorias](GET-saldos-mercadorias) e o custo referencial do produto.**_
* **valorAtributos:** combinação de atributos da grade que geraram este produto.
 * **nome:** nome do atributo da grade (string)
 * **valor:** valor do atributo para este produto (string)
 * **codigo:** código do valor do atributo (string)
* **referenciaBase:** lista de ids de categorias que compõem a referência base do produto (long)
* **idProdutoBaseGrade:** id do produto que foi usado como base para criação deste produto através da grade (long)

> *A quantidadeEmEstoque e o valorTotalEmEstoque variam de acordo com as entidades informadas como parâmetro.

### Exemplo

GET https://www.vpsa.com.br/apps/api/produtos

<pre>
[
   {
      "id":241,
      "ativo": false,
      "dataAlteracao":"27-01-2013 15:28:05",
      "dataCriacao":"21-01-2013 15:28:05",
      "idsFornecedores":[1],
      "idFabricante":155,
      "descricao":"GRANOLA 20G",
      "especificacao":"GRANOLA 20G SACHE",
      "peso":65.00,
      "codigoBarras":"6445662344598",
      "codigoInterno":"12322",
      "codigoSistema":"01.0000",
      "codigoReferenciaBase":"40.165.41.177.0002",
      "unidade":"UN",
      "categoria":"273 - ALIMENTOS",
      "classificacao":"CONSUMO",
      "origem":3,
      "fci":"B01F70AF-10BF-4B1F-848C-65FF57F616FE",
      "metodoControle":"ESTOCAVEL",
      "codigoNCM":"9999.99.99",
      "permiteVenda":false,
      "custoReferencial":30,
      "preco":65,
      "descontoMaximo":10.0,
      "comissao":0,
      "margemLucro":30.0,
      "estoqueMaximo":700,
      "estoqueMinimo":100,
      "quantidadeEmEstoque":27,
      "valorTotalEmEstoque":33168,
      "referenciaBase":[1,10,20],
      "listPrecoCusto":[
         {
            "entidade":1,
            "precoCusto":29.85
         },
         {
            "entidade":2,
            "precoCusto":32.02
         }
      ] 
   },
   {
      "id":242,
      "ativo": true,
      "dataAlteracao":"22-01-2013 17:21:05",
      "dataCriacao":"21-01-2013 15:28:05",
      "idsFornecedores":[12,55,60],
      "descricao":"CAMISETA AZUL P",
      "especificacao":"CAMISETA POLO AZUL P",
      "peso":45.00,
      "codigoBarras":"6465464654567",
      "codigoInterno":"12002",
      "codigoSistema":"02.0000",
      "codigoReferenciaBase":"40.165.41.179.0002",
      "codigoSKU":"40.165.41.179.6.0002",
      "unidade":"UN",
      "categoria":"273 - VESTUARIO",
      "classificacao":"REVENDA",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "codigoNCM":"9999.99.99",
      "permiteVenda":true,
      "custoReferencial":28.20,
      "preco":40.50,
      "descontoMaximo":0,
      "comissao":5.0,
      "margemLucro":60.0,
      "estoqueMaximo":100,
      "estoqueMinimo":10,
      "quantidadeEmEstoque":125,
      "valorTotalEmEstoque":3125,
      "idProdutoBaseGrade":26085,
      "referenciaBase":[1,10,20],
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
      ],
      "listPrecoCusto":[
         {
            "entidade":1,
            "precoCusto":31.85
         },
         {
            "entidade":2,
            "precoCusto":22.02
         }
      ] 
   }
]
</pre>