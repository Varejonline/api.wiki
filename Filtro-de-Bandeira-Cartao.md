Para informar a bandeira de cartão desejado , basta incluir na requisição algum dos seguintes parâmetro:

* **bandeiraCartao:** VISA, MASTERCARD,	OUTROS,	AMERICAN_EXPRESS, BANRISUL, CSHOP, AURA, ELO, HIPERCARD, SOROCRED, BNDES, DINERS_CLUB, CABAL, AGIPLAN, CREDIZ"

Serão retornados registros que foram criados ou alterados com a bandeira de cartão informada.

###Exemplos de uso

GET [https://www.vpsa.com.br/apps/api/negocioes-cartao/?bandeiraCartao=VISA](https://www.vpsa.com.br/apps/api/negocioes-cartao/?bandeiraCartao=VISA)

>Essa busca retornará apenas as negociações de cartão criados ou alterados (cancelados, por exemplo), cujo a bandeira seja igual VISA.