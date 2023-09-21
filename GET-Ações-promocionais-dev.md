### URLs

> GET https://integrador.varejonline.com.br/apps/api/acoes-promocionais

> GET https://integrador.varejonline.com.br/apps/api/acoes-promocionais/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)
* **descricao:**
* **localizador:** 
* **vigenciaInicio:** deve ser usado junto com vigenciaFim
* **vigenciaFim:** 
* **modalidades:** QUANTIDADE, VALOR, COMBINACAO Lista
* **objetivos:** [objetivos](https://github.com/Varejonline/api/wiki/A%C3%A7%C3%B5es-promocionais-objetivos) Lista


### Exemplo 1

Neste exemplo, a ação tem como alvo combinações de categorias de produtos, cada combinação possui seus prêmios.

> GET https://integrador.varejonline.com.br/apps/api/acoes-promocionais/?modalidades=COMBINACAO&quantidade=1

```javascript
{
    "id": 281,
    "nome": "Exemplo combinação de itens com estrutura mercadológica",
    "entidades": [
        {
            "id": 3,
            "nome": "DÉPOSITO CENTRAL",
            "documento": "00.000.000/0000-01"
        },
        {
            "id": 7,
            "nome": "TESTE AUTOMATIZADO - REAL",
            "documento": "00.000.000/0000-02"
        }
    ],
    "ativa": true,
    "considerarTodoEstoque": false,
    "integraRedeFranquia": false,
    "vigenciaInicial": "01-09-2023",
    "motivoDesconto": "exemplo desconto",
    "vigenciaFinal": "02-09-2023",
    "combinacoes": [
        {
            "combinacaoEstruturas": [
                {
                    "categoriasProduto": [1,11,7],
                    "quantidade": 1
                }
            ],
            "premios": [
                {
                    "desconto": 10,
                    "tipoConfiguracao": "MAIOR_VALOR_VENDA",
                    "pontoFidelidade": 0,
                    "tipoDesconto": "VALOR",
                    "tipoPremio": "DESCONTO_NO_ITEM_DE"
                }
            ]
        },
        {
            "combinacaoEstruturas": [
                {
                    "categoriasProduto": [1, 6],
                    "quantidade": 1
                },
                {
                    "categoriasProduto": [2, 8],
                    "quantidade": 2
                }
            ],
            "premios": [
                {
                    "produtos": [
                        {
                            "id": 24,
                            "descricao": "AGUA MINERAL SEM GÁS",
                            "codigoBarras": "7896451198143",
                            "codigoInterno": "102030",
                            "codigoSistema": "0042"
                        }
                    ],
                    "tipoConfiguracao": "PRODUTO",
                    "tipoPremio": "BRINDE"
                },
                {
                    "desconto": 5,
                    "tipoConfiguracao": "MENOR_VALOR_VENDA",
                    "tipoDesconto": "PERCENTUAL",
                    "tipoPremio": "DESCONTO_NO_ITEM_DE"
                }
            ]
        }
    ],
    "regra": {
        "modalidade": "COMBINACAO",
        "restricao": {
            "permiteAcumuloComOutrasAcoes": true,
            "documentoObrigatorio": false,
            "somentePagamentoDinheiro": false,
            "usoUnicoCliente": false,
            "utilizarAtivador": false
        }
    },
    "localizador": "exemplo localizador",
    "objetivo": "BAIXAR_EXCESSO_ESTOQUE"
}
```

### Exemplo 2
Neste exemplo, a ação tem como alvo uma lista de produtos, onde a cada 2 quantidades vendidas (faixa fixa), premia-se R$ 10,00 de desconto no total dos itens da ação promocional.

> GET https://integrador.varejonline.com.br/apps/api/acoes-promocionais?modalidades=QUANTIDADE&quantidade=1

```javascript
 {
        "id": 301,
        "nome": "Exemplo modalidade quantidade com faixa fixa",
        "objetivo": "ELEVAR_VENDAS_CURTO_PRAZO",
        "item": {
            "produtos": [
                {
                    "id": 25,
                    "descricao": "JOGO VIDEO GAME NOVO",
                    "codigoBarras": "7891033760398",
                    "codigoSistema": "0062"
                },
                {
                    "id": 26,
                    "descricao": "JOGO VIDEO GAME SEMINOVO",
                    "codigoBarras": "7891000248768",
                    "codigoSistema": "0063"
                }
            ]
        },
        "entidades": [
            {
                "id": 3,
                "nome": "DÉPOSITO CENTRAL",
                "documento": "00.000.000/0000-02"
            }
        ],
        "ativa": true,
        "considerarTodoEstoque": false,
        "integraRedeFranquia": false,
        "vigenciaInicial": "01-09-2023",
        "vigenciaFinal": "02-09-2023",
        "regra": {
            "modalidade": "QUANTIDADE",
            "restricao": {
                "permiteAcumuloComOutrasAcoes": true,
                "documentoObrigatorio": true,
                "somentePagamentoDinheiro": false,
                "usoUnicoCliente": true,
                "utilizarAtivador": false
            },
            "faixaFixa": {
                "valorBase": 2,
                "premios": [
                    {
                        "desconto": 10,
                        "tipoDesconto": "VALOR",
                        "tipoPremio": "DESCONTO_ITENS_ACAOPROMOCIONAL"
                    }
                ]
            }
        }
    }
```

