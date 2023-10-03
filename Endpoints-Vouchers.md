# Funcionamento dos Endpoints

Para manutenção de vouchers, são disponibilizados alguns endpoints. Cada endpoint possui particularidades e funções específicas:

## [GET Vouchers](https://github.com/Varejonline/api/wiki/GET-Vouchers) - Api para obtenção dos vouchers

## [POST Voucher](https://github.com/Varejonline/api/wiki/POST-Voucher) - Criação de um voucher

## [PUT Voucher](https://github.com/Varejonline/api/wiki/PUT-Voucher) - Editar um voucher criado anteriormente

## [PUT Produtos](https://github.com/Varejonline/api/wiki/PUT-Produtos)
**Particularidades:** 
* Se estiver sendo realizado o PUT de um SKU que faz parte de uma grade, somente os campos específicos daquele SKU serão atualizados. Para atualizar os campos padrões de toda a grade, deve ser atualizado o produto base.

# Notas Importantes sobre Integração de Grades

Não é permitido o cadastro de duas mercadorias ativas com mesmo nome ou código. Em outras palavras, os campos: código de barras, código sistema e o nome da mercadoria devem ser únicos por produto cadastrado, inclusive para produtos base. Este último, pode ser parametrizado para permitir sua repetição nos parâmetros do sistema.

Em geral, ao configurar uma grade de produtos, utiliza-se o campo codigoSistema do produto base para definir a referência base da grade e o campo codigoSistema do item da grade para definir o código SKU. Também é recomendado que se siga o padrão de mercado que define que o código SKU é composto pelo código da referência mais um discriminador do item na grade.
