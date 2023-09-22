# Roteiro de integração com ecom
 
Preparamos um roteiro para direcionamento da construção de integrações com plataformas de e-commerce.

# Escopo da integração

1. Integração dos produtos da VO para o Ecom
1. Integração da posição de estoque da VO para o Ecom
1. Integração dos clientes do Ecom para a VO
1. Integração das vendas do Ecom para a VO

## 1 - Integração dos produtos VO para Ecom

Aplicável nos cenários em que o cadastro do produto do ecommerce será alimentado pelo ERP VO.

Endpoint e fluxo:

[GET Produtos](https://github.com/Varejonline/api/wiki/GET-Produtos)

Utilize este endpoint para coletar os produtos novos e alterados no ERP VO.

Sugerimos o uso dos seguintes filtros:
* somenteComFotos: Filtra somente produtos com fotos (true) ou todos (false)
* somenteEcommerce: Filtra somente produtos integráveis no ecommerce (true) ou todos (false)
* somenteMarketplace: Filtra somente produtos integráveis no marketplace (true) ou todos (false)

No cadastro de produtos do varejOnline é possível informar quais produtos fazem parte do catálogo disponibilizado online. Caso o cliente utilize esse recurso, a integração pode captar apenas dados de produtos marcados utilizando as flags citadas.

O cadastro de produtos opera no sistema de [webhooks](https://github.com/Varejonline/api/wiki/Entenda-o-Webhook), portanto, pode ser contruído um fluxo de integração unitário para acobertar integrações das alterações ou criações de produtos. 

## 2 - Integração da posição de estoque da VO para o Ecom

Objetivo: Manter a posição de estoque do ecom alinhado ao saldo em estoque disponível na loja física ou no estoque que atende o ecom.

Endpoint e fluxo:

[GET Saldos Líquidos](https://github.com/Varejonline/api/wiki/GET-saldos-liquidos-mercadorias)

Utilize este endpoint para coletar as atualizações de estoque das mercadorias no ERP VO.

Sugerimos o uso dos seguintes filtros:
* somenteEcommerce: Permite filtrar somente produtos integráveis no ecommerce (true) ou todos (false) 
* somenteMarketplace: Permite filtrar somente produtos integráveis no marketplace (true) ou todos (false)

Lembrando que para utilizar esse recurso é necessário que o cliente informe quais produtos fazem parte do seu catálogo online.

Visto que o controle de estoques não opera no sistema de webhooks, sugerimos o uso da [coleta incremental](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Altera%C3%A7%C3%A3o).