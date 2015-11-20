Alguns serviços podem ser filtrados por terceiro
* **terceiro:** referente ao id do terceiro

Por padrão, se não forem informado este parâmetro, o Varejonline trará os resultados de todos os terceiros.

## Exemplos de uso
Busca da primeira página

GET https://integrador.varejonline.com.br/apps/api/pedidos/?terceiro=1

>Essa busca trará os resultados somente dos pedidos deste terceiro.


Busca sem informar parâmetros

GET https://integrador.varejonline.com.br/apps/api/pedidos

>Como não foi informado o terceiro, o Varejonline trará os pedidos de todos os terceiros.