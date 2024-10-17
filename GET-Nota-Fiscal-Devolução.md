### URLs

GET https://integrador.varejonline.com.br/apps/api/notas-fiscal-devolucao

GET https://integrador.varejonline.com.br/apps/api/notas-fiscal-devolucao/:id

### Parâmetros

* **entidades**: [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)

* **inicio**: [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Pagina%C3%A7%C3%A3o-de-resultados)

* **quantidade**: [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Pagina%C3%A7%C3%A3o-de-resultados)

* **alteradoApos**: [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Altera%C3%A7%C3%A3o)

* **desde**: [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)

* **ate**: [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)

### Retorno

* **id**: id da nota (long)

* **numeroNotaFiscal**: número do documento fiscal da nota de mercadoria. (long)

* **entidade** [entidade](https://github.com/Varejonline/api/wiki/GET-entidades): entidade da nota (objeto complexo)

* **id**: id da entidade (long)

* **nome**: nome da entidade (string)

* **emitente**: [terceiro](https://github.com/Varejonline/api/wiki/GET-terceiros) remetente da nota (objeto complexo)

* **id**: id do emitente(long)

* **nome**: nome do emitente(string)

* **documento**: documento do emitente(string)

* **valorTotalProdutos**: valor total da nota (decimal)

* **valorTotalCofins**: valor total cofins da nota (decimal)

* **valorTotalFcpSt**: valor total FcpSt da nota (decimal)

* **valorTotalNota**: valor total da nota (decimal)

* **BaseII**: valor BaseII da nota (decimal)

* **valorTotalII**: valor total II da nota (decimal)

* **valorTotalIof**: valor total Iofda nota (decimal)

* **dataCadastro**: data cadastro da nora (string)

* **idUsuario**: id so usuario (long)

* **valorTotalPis**: valor total Pis da nota (decimal)

* **valorTotalIpi**: valor total Ipi da nota (decimal)

* **itens**: lista de itens da nota

  * **produto**: dados do produto (objeto complexo)

    * **id**: id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)

    * **descricao**: id da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)

    * **codigoSistema**: Código Sistema da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)
  
    * **codigoInterno**: Código Interno da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)

    * **codigoBarras**: Código de Barras da [mercadoria](https://github.com/Varejonline/api/wiki/GET-Produtos)

    * **cstPis**: Cstpis da nota (decimal)

    * **quantidade**: quantidade do produto (decimal)

    * **valorUnitario**: valor unitário do produto na nota (decimal)

    * **valorFrete**: valor de frete do item (decimal)

    * **valorOutros**: outros valores do item (decimal)

    * **valorSeguro**: valor de seguro do item (decimal)

    * **valorUnitario**: valor unitario do item (decimal)

    * **valorDesconto**: valor do desconto do item (decimal)

    * **percentualIpi**: valor percentual do ipi (decimal)

    * **Csticms**: CstICMS da nota (decimal)

    * **Cstcofins**: CstConfins da nota (decimal)

    * **Cstipi**: CstIpi da nota (decimal)

    * **valorFcpSt**: valorFcpSt da nota (decimal)

    * **valorIcms**: valorIcms da nota (decimal)

    * **aliquotaFcpSt**: aliquotaFcpSt da nota (decimal)

    * **percentualPartilha**: percentualPartilha da nota (decimal)

    * **percentualIpi**: percentualIpi da nota (decimal)

    * **valorBaseCst**: valorBaseCst da nota (decimal)

    * **origemProduto**: numero de origem do produto na nota (long)

    * **valorFcp**: valorFcp da nota (decimal)

    * **valorSt**: valorSt da nota (decimal)

    * **percentualPis**: percentualPis da nota (decimal)

    * **valorII**: valorII da nota (decimal)

    * **percentualReducaoCofins**: percentualReducaoCofins da nota  decimal)

    * **percentualIcms**: percentualIcms da nota  (decimal)

    * **quantidadeDevolvida**: quantidade de produto devolvida (long)

    * **percentualReducaoIcms**: percentualReducaoIcms da nota (decimal)

    * **valorPercentualIva**: valorPercentualIva da nota  (decimal)

    * **valorBaseCalculoCofins**: valorBaseCalculoCofins da nota (decimal)

    * **valorBaseCalculoIpi**: valorBaseCalculopi da nota (decimal)

    * **valorFcpStRest**: valorFcpStRest da nota (decimal)

    * **valorBaseCalculoFcpSt**: valorBaseCalculoFcpSt da nota (decimal)

    * **aliquotaIcmsSn**: aliquotaIcmsSn da nota (decimal)

    * **valorIcmsDesoneracao**: valorIcmsDesinaracao da nota (decimal)

    * **valorBaseCalculoPis**: valorBaseCalculoPis da nota (decimal)

    * **aliquotaInterestadual**: aliquotaInterestadual da nota (decimal)
              
    * **valorPis**: valorPis da nota valorPis (decimal)

    * **valorCofins**: valorConfins da nota (decimal)

### EXEMPLO

``` javascript


{
        "numeroNotaFiscal": 398051,
        "valorTotalProdutos": 1992.25,
        "valorTotalCofins": 0,
        "valorTotalFcpSt": 0,
        "id": 9,
        "entidade": {
            "id": 2,
            "nome": "LOJA NFCE - LUCRO PRESUMIDO"
        },
        "valorTotalNota": 1992.25,
        "baseII": 0,
        "valorTotalII": 0,
        "valorTotalIof": 0,
        "dataCadastro": "10-10-2024",
        "emitente": {
            "id": 2,
            "nome": "EMPRESA SIMPLES NACIONAL",
            "documento": "24208642000149"
        },
        "idUsuario": 1,
        "valorTotalPis": 26.36,
        "valorTotalIpi": 0,
        "produtos": [
            {
                "cstPis": 4,
                "cstCofins": 4,
                "cstIpi": 4,
                "valorProduto": 2,
                "cstIcms": 20,
                "valorFcpSt": 0,
                "valorIpi": 0,
                "aliquotaFcpSt": 0,
                "valorIcms": 0,
                "percentualPartilha": 0,
                "percentualIpi": 0,
                "valorBaseCst": 0,
                "origemProduto": 1,
                "valorFcp": 0,
                "valorSt": 0,
                "percentualPis": 0,
                "aliquotaFcp": 0,
                "valorII": 0,
                "percentualReducaoCofins": 9.9,
                "percentualIcms": 7,
                "quantidadeDevolvida": 1,
                "percentualReducaoIcms": 0,
                "valorPercentualIva": 0,
                "valorBaseCalculoCofins": 1850.55,
                "valorBaseCalculoIpi": 0,
                "valorFcpStRest": 0,
                "valorBaseCalculoFcpSt": 0,
                "aliquotaIcmsSn": 0,
                "valorIcmsDesoneracao": 129.55,
                "valorBaseCalculoPis": 0,
                "aliquotaInterestadual": 0,
                "quantidade": 1,
                "valorPis": 0,
                "valorUnitario": 20,
                "valorCofins": 0,
                "produto": {
                    "id": 24
                }
            },
            {
                "cstPis": 4,
                "cstCofins": 4,
                "cstIpi": 4,
                "valorProduto": 2,
                "cstIcms": 20,
                "valorFcpSt": 0,
                "valorIpi": 0,
                "aliquotaFcpSt": 0,
                "valorIcms": 0,
                "percentualIpi": 0,
                "valorBaseCst": 0,
                "origemProduto": 1,
                "valorFcp": 0,
                "valorSt": 0,
                "percentualPis": 0,
                "aliquotaFcp": 0,
                "percentualReducaoCofins": 9.9,
                "percentualIcms": 7,
                "quantidadeDevolvida": 1,
                "valorPercentualIva": 0,
                "valorBaseCalculoCofins": 1850.55,
                "valorBaseCalculoIpi": 0,
                "valorFcpStRest": 0,
                "valorBaseCalculoFcpSt": 0,
                "aliquotaIcmsSn": 0,
                "valorIcmsDesoneracao": 129.55,
                "valorBaseCalculoPis": 0,
                "aliquotaInterestadual": 0,
                "quantidade": 1,
                "valorPis": 0,
                "valorUnitario": 20,
                "valorCofins": 0,
                "produto": {
                    "id": 24
                }
            }
        ],
}
```


