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
