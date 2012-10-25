### URL

GET https://www.vpsa.com.br/apps/api/contas-disponibilidade

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **id:** id da conta (long)
* **nome:** nome da conta (string)
* **valor:** soma do valor disponível na conta para as entidades informadas. Se não for informada a lista de entidades, serão somados os valores de todas as entidades às quais o usuário tem acesso (decimal) *
* **tipo:** tipo da conta (string). Os valores possíveis são CAIXA e BANCO.

> *Estes valores variam de acordo com as entidades informadas como parâmetro.

### Exemplo

GET https://www.vpsa.com.br/apps/api/contas-disponibilidade

<pre>
[
   {
      "id":6,
      "nome":"CAIXA",
      "valor":30306.29,
      "tipo":"CAIXA"
   },
   {
      "id":913,
      "nome":"C/C - BANCO SANTANDER BANESPA - 2181 - 130170",
      "valor":17231.08,
      "tipo":"BANCO"
   }
]
</pre>