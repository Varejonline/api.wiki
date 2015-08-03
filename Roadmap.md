Acompanhe este Roadmap e prepare-se para as atualizações da API. 

**Descontinuação de atributos:**
* [GET Produtos](/VPSA/api/wiki/GET produtos) **(Prazo para adequação: 01/09/2015)**
 * idsFornecedores: Será substituído pelo campo cnpjFornecedores
 * idProdutoBaseGrade: Foi incluído o atributo mercadoriaBase com os campos id, codigoSistema e nome do produto base.
 * codigoReferenciaBase: O valor deste atributo passou a ser informado no campo codigoSistema quando for produto simples ou no campo mercadoriaBase.codigoSistema quando for um produto item de grade.
 * codigoSKU: O valor deste atributo passou a ser informado no campo codigoSistema.
 * referenciaBase: Os ids das categorias passarão a ser informados pelo novo atributo categorias.

**Nova API de Notificação:** 

Gere notificações aos usuários do ERP VPSA sobre eventos externos ao ERP. Por exemplo: Notifique mudanças realizadas em seu aplicativo por algum fluxo de negócio realizado, que gerou algum resultado para o usuário notificado.

**Quando será disponibilizada:**

A nova API será disponibilizada em meados de Agosto de 2015