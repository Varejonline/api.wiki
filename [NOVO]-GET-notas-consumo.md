### URLs

GET https://www.vpsa.com.br/apps/api/notas-consumo

GET https://www.vpsa.com.br/apps/api/notas-consumo/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id da nota fiscal (long)
* **tipo:** tipo da nota (string). Os valores possíveis são: ENTRADA e SAIDA
* **modelo:** modelo da nota (string). Os modelos existentes são: AGUA, ENERGIA_ELETRICA, GAS, COMUNICACAO e TELECOMUNICACAO.
* **idTerceiroRemetente:** id do terceiro remetente da nota (long)
* **idTerceiroDestinatario:** id do terceiro destinatário da nota (long)
* **cfop:** código CFOP da operação (integer)
* **valorTotal:** 

### Exemplo

GET https://www.vpsa.com.br/apps/api/notas-consumo

<pre>

</pre>