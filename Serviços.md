### Endereços 
* https://www.vpsa.com.br/apps/api/servicos
* https://www.vpsa.com.br/apps/api/servicos/{idServico}

### Parâmetros
* idServico: id do serviço

### Retorno 
<pre>[
{
   "id":1,
   "descricao":"NOMESERVICO",
   "classificacao":"SERVICO_ICMS",
   "especificacao":"ESPECIFICACAO",
   "tempoExecucaoMinimo":999,
   "tipoServico":"CODIGO - DESCRICAO",
   "descontoMaximo":888,
   "precoVenda":456,
   "categoria":"1 - CATEGORIA"
}
]</pre>
* id: id do serviço (long)
* descricao: nome/breve descrição do serviço (string)
* classificacao: classificação do serviço (ISS/ICMS) (string)
* especificacao: detalhamento do serviço (string)
* tempoExecucaoMinimo: tempo de execução mínimo do serviço (long) (não obrigatório)
* tipoServico: código e descrição do tipo serviço (string)
* descontoMaximo: valor de desconto máximo do serviço (decimal)
* precoVenda: valor de venda (decimal) (não obrigatório)
* categoria: categoria do serviço (string)

### Exemplo de uso
* https://www.vpsa.com.br/api/servicos
* https://www.vpsa.com.br/api/servicos/1
