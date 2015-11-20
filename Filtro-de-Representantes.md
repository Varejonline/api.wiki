Alguns serviços da API retornam recursos que estão relacionados a representantes específicos.

Para informar os representantes desejados em uma requisição, basta informar um parâmetro:

* **representantes:** lista de ids dos representantes desejados, separados por vírgula.

Por padrão, se não for informado o parâmetro, o Varejonline assumirá que se deseja obter os recursos relacionados à todos os representantes da base Varejonline.

### Exemplos de uso

GET https://integrador.varejonline.com.br/apps/api/comissao/?representantes=1,3,6&desde=01/03/2015&ate=31/03/2015
>Essa busca retornará as apurações de comissão associadas aos representantes com ids 1, 3 e 6.
