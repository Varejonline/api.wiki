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
* **descricao**: descrição do plano de pagamento (String)
* **acrescimo**: valor do acréscimo do plano(BigDecimal)
* **valorMinimo**: valor mínimo para o plano(BigDecimal)
* **numeroParcelas**: número de parcelas do plano(int)
* **padrao**: indica se o plano de pagamento é o padrão(boolean)
* **ativo**: indica se o plano de pagamento está ativo(boolean)
* **dataAlteracao:** última data de alteração do plano de pagamento, no formato dd-mm-aaaa hh:mi:ss (string)
* **dataCriacao**: indica a data de criação do plano de pagamento(String)
* **sugestaoVencimento**: (boolean)
* **tipo**: Tipo do plano de pagamento. Este parâmetro pode assumir os seguintes valores: AVULSO, AVISTA,	FIXO, VARIAVEL (String)
* **periodo**: (String)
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