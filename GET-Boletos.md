### URLs

GET https://www.vpsa.com.br/apps/api/boletos

GET https://www.vpsa.com.br/apps/api/boletos/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **alteradoApos:** [veja como funciona este filtro] (Filtro-de-Data-Alteracao)
* **idCarteiraCobranca:** id da carteira de cobrança utilizada para emitir o boleto
* **idContaReceber:** id do conta a receber para o qual o boleto foi emitido

### Retorno

* **id:** id do boleto (long)
* **dataCriacao:** data de criação do boleto, no formato dd-mm-aaaa hh:mi:ss (string)
* **dataAlteracao:** última data de alteração do boleto, no formato dd-mm-aaaa hh:mi:ss (string)
* **dataVencimento:** data de vencimento do boleto, no formato dd-mm-aaaa (string)
* **banco:** código do banco(string)
* **agencia:** código da agência(string)
* **contaCorrente:** código da Conta Corrente(string)
* **nossoNumero:** nosso número utilizado no boleto(string)
* **cedente:** cedente (string)
* **sacado:** sacado (string)
* **valor:** valor do boleto (decimal)
* **idCarteiraCobranca:** id da carteira de cobrança utilizada para emitir o boleto (long)
* **idContaReceber:** id do conta a receber utilizado para emitir o boleto (long)


### Exemplo

GET https://www.vpsa.com.br/apps/api/niveis-categoria-produto

<pre>
[
   {
      "id":1,
      "dataCriacao":"01-01-2014 14:00:00",
      "dataAlteracao":"01-01-2014 14:00:00",
      "dataVencimento":"01-03-2014",
      "banco":"033",
      "agencia":"144",
      "contaCorrente": "111001",
      "nossoNumero": "31-07-2013 11:13:04",
      "cedente": 1,
      "sacado": 1,
      "valor": 1,
      "idCarteiraCobranca": 1,
      "idContaReceber": 1,
   },
   {
      "id":2,
      "nome":"SANDÁLIAS",
      "origem":0,
      "metodoControle":"ESTOCAVEL",
      "classificacao":"REVENDA",
      "unidade":"UN",
      "categoriaPai": [1],
      "ativo": true,
      "dataAlteracao": "31-07-2011 10:10:00",
      "nivel": 2
   }
]</pre>