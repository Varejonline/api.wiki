### URLs

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco/:id

### Parâmetros

* **entidades:** [Veja como Funciona este Filtro](https://github.com/Varejonline/api/wiki/Filtro-de-Entidades)
* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno

* **id:** id da tabela de preços (long). A tabela de ID "1" é sempre a tabela padrão do sistema.
* **nome:** nome da tabela de preços (String)
* **idsEntidades:** ids das [entidades](https://github.com/Varejonline/api/wiki/GET-entidades) para as quais a tabela de preços é válida (array)
* **idsClassificacoesClientes:** ids das classificações de cliente para as quais a tabela de preços é válida (array)
* **disponivel:** indica se a tabela de preços está disponível para uso no momento da consulta. As tabelas de preços podem ter uma vigência configurável, podendo estar disponíveis apenas entre datas específicas ou durante um período específico do dia (boolean)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/tabelas-preco

```javascript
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
```