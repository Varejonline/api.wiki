**URL**

**POST**  https://integrador.varejonline.com.br/apps/api/notas-fiscal-devolucao

**PARÂMETROS**

Envie um JSON no corpo da requisição, contendo:

* **fornecedor:** [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) fornecedor da nota (objeto complexo)
   * **id**: id do fornecedor da nota

* **emitente:** [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) remetente da nota (objeto complexo)
   * **id**: id do emitente da nota

* **destinatario:** [empresa](https://github.com/Varejonline/api/wiki/GET-empresas) destinataria da nota (objeto complexo)
   * **id**: id do destinatario da nota

* **entidade:** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades) utilizada (obrigatório) (objeto complexo)
    * **id:** id da entidade (opcional) (long)
    * **documento:** documento da entidade (opcional) (string)

  
* **numeroNotaFiscal**: numero da nota fiscal (long)

* **chaveNotaFiscal**: numero da chave da nota fiscal (long)

* **dataEmissão**: data de emissão da nota (string)

* **idUsuario**: id do usuario (long)

* **valorTotalProduto**: valor total dos produtos da nota (decimal)

* **valorFrete**: valor do frete da nota (decimal)

* **valorSeguro**: valor do seguro da nota (decimal)

* **valorDesconto**: valor do desconto da nota (decimal)

* **valorTotalIpi**: valor total do ipi da nota (decimal)

* **valorIpiDevolvido**: valor ipi devolvido (decimal)

* **valorTotalPis**: valor total do pis da nota (decimal)

* **valorOutros**: outros valores contido na nota (decimal)

* **valorTotalNota**: valor total da nota (decimal)

* **valorBaseCalculoTotal**: valor total base de calculo (decimal)

* **valorTotalProdutos**: valor total dos produtos (decimal)

* **valorTotalCofins**: valor total do cofins da nota (decimal)

* **valorTotalII**: valor total II da nota (decimal)

* **valorTotalIof**: valor total Iof da nota (decimal)

* **valorTotalDespesasAduaneiras**: valor das despesas aduaneiras da nota (decimal)

* **valorTotalFcpSt**: valor total do FcpSt da nota (decimal)

* **baseII**: valor base II da nota (decimal)

* **produtos**: lista de produtos da nota

  * **produto**:(obrigatório informar um dos critérios para a busca do produto. Utiliza-se o primeiro critério da ordem)

    * **id**: id do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)

    * **codigoSistema**: código de sistema do [produto](https://github.com/Varejonline/api/wiki/GET-Produtos)
   
    * **valorProduto**: valor do produto (decimal)

    * **quantidade**: quantidades de produtos (long)

    * **valorUnitario**: valor unitário do produto (decimal)

    * **quantidadeDevolvida**: quantidade de produtos a ser devolvida (long)

    * **origemProduto**: origem do produto (long)

    * **cstIcms**: cstIcms da nota (decimal)

    * **percentualReducaoCofins**: percentual redução cofins da nota (decimal)

    * **valorBaseCalculo**: valor base de calculo (decimal)

    * **valorBaseCalculoCofins**: valor base de calculo cofins (decimal)

    * **valorIcms**: valor icms (decimal)

    * **percentualIcms**: percentual icms (decimal)

    * **cstIpi**: cst Ipi (decimal)

    * **valorIpi**: valor ipi (decimal)

    * **cstPis**: cst pis (decimal)

    * **valorPis**: valor pis (decimal)
 
    * **cstCofins**: cst cofins (decimal)

    * **valorCofins**: valor cofins (decimal)

    * **valorBaseCalculoIpi**: valor base de calculo ipi (decimal)

    * **valorBaseCalculoPis**: valor base de calculo pis (decimal)

    * **percentualPis**: percentual pis (decimal)

    * **valorIpiDevolvido**: valor ipi devolvido (decimal)

    * **aliquotaInterestadual**: aliquota interestadual (decimal)

    * **aliquotaFcp**: aliquota Fcp (decimal)

    * **aliquotaFcpSt**: aliquota FcpSt (decimal)

    * **valorBaseCalculoFcpSt**: valor base de calculo FcpSt (decimal)

    * **aliquotaIcmsSn**: aliquota icmsSn (decimal)

    * **valorPercentualIva**: valor percentual Iva (decimal)

    * **percentualIpi**: percentual ipi (decimal)

    * **valorFcp**: valor fcp (decimal)

    * **valorIcmsDesoneracao**: valor icms desoneração (decimal)

    * **valorBaseCst**: valor base cst (decimal)

    * **valorSt**: valor st (decimal)

    * **valorFcpSt**: valor FcpSt (decimal)

    * **valorFcpStRest**: valor FcpStRest (decimal)

    * **valorII**: valor II (decimal)

    * **percentualPartilha**: percentual partilha (decimal)

    * **valorBaseCalculoIcms**: valor base Calculo icms (decimal)

    * **percentualReducaoIcms**: percentual redução icms (decimal)


**Observações**

 Formatos aceitos na string de data: "dd-mm-aaaa" ou "dd-mm-aaaa hh:mm:ss".

**Retorno**

 * **Sucesso**:

HTTP STATUS 201 – CREATED
* **Body**: id do pedido de compra gerado

Requisição inválida:

HTTP STATUS 400 – BAD REQUEST
* **Body**: mensagem de erro

**Exemplo**

``` javascript

{
    "fornecedor" :{
        "id" : 199
    },
    "emitente": {
        "id": 2
    },
    "destinatario": {
        "id": 2
    },
    "entidade": {
            "id": 2
        },
 
    "numeroNotaFiscal": 398051,
    "chaveNotaFiscal": 2745796,
    "dataEmissao": "25/07/2024",
    "idUsuario": 1,
    "valorTotalProduto": "1992.25",
    "valorFrete": "0.00",
    "valorSeguro": "0.00",
    "valorDesconto": "0.00",
    "valorTotalIpi": "0.00",
    "valorIpiDevolvido": "0.00",
    "valorTotalPis": "26.36",
    "valorOutros": "0.00",
    "valorTotalNota": "1992.25",
    "valorBaseCalculoTotal" : "1850.55",
    "valorTotalProdutos" : "1992.55",
    "valorTotalCofins" : "0.00",
    "valorTotalII": "0.00",
    "valorTotalIof": "0.00",
    "valorTotalDespesasAduaneiras": "0.00",
    "valorTotalFcpSt" : "0.00",
    "baseII" : "0.00",
    "produtos": [
        {
            "produto": {
                "id": 24
            },
            "valorProduto": "2",
            "quantidade": "1",
            "valorUnitario": "20.00",
            "quantidadeDevolvida": "1",
            "origemProduto" : 1,
            "cstIcms" : "20",
            "percentualReducaoCofins": "9.9",
            "valorBaseCalculo": "60.54",
            "valorBaseCalculoCofins": "1850.55",
            "valorIcms" : "0.00",
            "percentualIcms": "7",
            "cstIpi": "4",
            "valorIpi": "0",
            "cstPis": "4",
            "valorPis": "0",
            "cstCofins": "4",
            "valorCofins" : "0.00",
            "valorBaseCalculoIpi" : "0.00",
            "valorBaseCalculoPis": "0.00",
            "percentualPis" : "0.00",
            "valorIpiDevolvido" : "0.00",
            "aliquotaInterestadual" : "0.00",
            "aliquotaFcp" : "0.00",
            "aliquotaFcpSt" : "0.00",
            "valorBaseCalculoFcpSt" : "0.00",
            "aliquotaIcmsSn" : "0.00",
            "valorPercentualIva" : "0.00",
            "percentualIpi" : "0.00",
            "valorFcp": "0.00",
            "valorIcmsDesoneracao": "129.55",
            "valorBaseCst": "0.00",
            "valorSt": "0.00",
            "valorFcpSt": "0.00",
            "valorFcpStRest": "0.00",
            "valorII": "0.00",
            "percentualPartilha" : "0.00",
            "valorBaseCalculoIcms" : "0.00",
            "percentualReducaoIcms" : "0.00"
        },
}
```
