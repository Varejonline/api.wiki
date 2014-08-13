### URLs

GET https://www.vpsa.com.br/apps/api/plano-pagamento

GET https://www.vpsa.com.br/apps/api/plano-pagamento/:id


### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **desde:** [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** [veja o filtro de datas] (Filtro-de-Datas)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)


### Retorno
    
* **id:** id do plano de pagamento (Long)
* **descricao**: (String)
* **acrescimo**: (BigDecimal)
* **valorMinimo**: (BigDecimal)
* **numeroParcelas**: (int)
* **padrao**: (boolean)
* **ativo**: (boolean)
* **dataAlteracao**: (String)
* **dataCriacao**: (String)
* **sugestaoVencimento**: (boolean)
* **tipo**: (String)
* **periodo**: (String)
* **dataAlteracao:** última data de alteração do pedido, no formato dd-mm-aaaa hh:mi:ss (string)
* **parcelas:** lista de parcelas do plano de pagamento:
	* **id:** numero da parcela (long)
	* **porcentagem:** numero da parcela (BigDecimal )
	* **dia:** numero da parcela (Integer)
	* **quantidadeDias:** numero da parcela (Integer)


### Exemplo

GET https://www.vpsa.com.br/apps/api/plano-pagamento

<pre>
[
   
]
</pre>