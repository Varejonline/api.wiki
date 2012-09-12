### Endereços 
GET https://www.vpsa.com.br/apps/api/classificacoes-clientes

GET https://www.vpsa.com.br/apps/api/classificacoes-clientes/{id}

### Parâmetros

* **id:** id da classificação de cliente

### Retorno

<pre>
[
  {
     "id":1,
     "nome":"PADRÃO",
     "idsTerceiros":[1,12,11,5,10,15,9]
  }
]
</pre>

* **id:** id da classificação (long)
* **nome:** nome da classificação (String)
* **idsTerceiros:** ids dos terceiros inclusos na classificação (array) [Vide API de Terceiros]

### Exemplo de uso 
GET https://www.vpsa.com.br/apps/api/classificacao-clientes

GET https://www.vpsa.com.br/apps/api/classificacao-clientes/1