### Definição

Atendimentos realizados pelos vendedores durante a operação da loja. 

Seu uso mais comum está no cálculo da taxa de conversão de vendas.

### URLs

GET https://integrador.varejonline.com.br/apps/api/representantes/atendimentos

GET https://integrador.varejonline.com.br/apps/api/representantes/atendimentos/:idRepresentante

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **id:** id único do registro de atendimentos (long)
* **representanteId:** id do [vendedor](/Varejonline/api/wiki/GET-representantes) associado aos atendimentos (long)
* **entidadeId:** id da [entidade](/Varejonline/api/wiki/GET entidades) associada aos atendimentos (long)
* **dataAtendimento:** Data do movimento contabilizado no formato dd-mm-aaaa (string)
* **quantidadeAtendimento:** Quantidade de atendimentos realizados pelo vendedor na data do registro (long)

### Exemplo

GET https://integrador.varejonline.com.br/apps/api/representantes/atendimentos

<pre>
[
   {
      "id":1,
      "representanteId":1,
      "entidadeId":1,
      "dataAtendimento":"20-01-2013 11:44:45",
      "quantidadeAtendimento":10
   }
]</pre>