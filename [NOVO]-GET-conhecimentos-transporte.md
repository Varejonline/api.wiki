Lista os conhecimentos de transporte, tanto de entrada quanto de saída.

### URLs

GET https://www.vpsa.com.br/apps/api/conhecimentos-transporte

GET https://www.vpsa.com.br/apps/api/conhecimentos-transporte/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)

### Retorno

* **id:** id do conhecimento de transporte (long)
* **tipo:** tipo do conhecimento de transporte (string). Os valores possíveis são: ENTRADA e SAIDA
* **modelo:** modelo do conhecimento de transporte (string). Os modelos existentes são: CTE e IMPRESSO.
* **data:** data de emissão do conhecimento de transporte (string)
* **idTerceiroRemetente:** id do terceiro remetente (long)
* **idTerceiroDestinatario:** id do terceiro destinatário (long)
* **status:** status do conhecimento de transporte (string). Os valores possíveis são EMITIDO e CANCELADO.
* **cfop:** código CFOP da operação (integer)
* **valorTotal:** valor total do conhecimento de transporte (decimal)
* **icms:** dados do ICMS aplicado ao conhecimento de transporte (segue a estrutura comum abaixo)
* **cofins:** dados do COFINS aplicado ao conhecimento de transporte (segue a estrutura comum abaixo)
* **pis:** dados do PIS aplicado ao conhecimento de transporte (segue a estrutura comum abaixo)

Estrutura comum para tributos:
   * **base:** valor da base de cálculo do tributo (decimal)
   * **aliquota:** valor da alíquota aplicada (decimal)
   * **valor:** valor do tributo (decimal)
   * **cst:** código de situação tributária (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/conhecimentos-transporte

<pre>

</pre>