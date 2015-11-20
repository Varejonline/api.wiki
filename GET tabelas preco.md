### URLs

GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)

### Retorno

* **id:** id da tabela de preços (long). A tabela de ID "1" é sempre a tabela padrão do sistema.
* **nome:** nome da tabela de preços (String)
* **idsEntidades:** ids das entidades para as quais a tabela de preços é válida (array)
* **idsClassificacoesClientes:** ids das classificações de cliente para as quais a tabela de preços é válida (array)
* **disponivel:** indica se a tabela de preços está disponível para uso no momento da consulta. As tabelas de preços podem ter uma vigência configurável, podendo estar disponíveis apenas entre datas específicas ou durante um período específico do dia (boolean)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

<pre>
[
   {
      "id":36,
      "nome":"PLANO FINAL DE ANO",
      "idsEntidades":[120],
      "idsClassificacoesClientes":[21, 32],
      "disponivel":false
   },
   {
      "id":26,
      "nome":"PLANO VERAO",
      "idsEntidades":[83],
      "idsClassificacoesClientes":[21, 11, 19],
      "disponivel":true
   }
]
</pre>