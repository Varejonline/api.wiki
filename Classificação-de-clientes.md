## API de Classificação de Cliente

### Endereços 
* https://www.vpsa.com.br/api/classificacao-clientes
* https://www.vpsa.com.br/api/classificacao-clientes/{idClassificacao}

### Parâmetros
idClassificacao: id da classificação de cliente

### Retorno 

<pre>[
  {
          "id":1,
          "nome":"PADRÃO",
          "idsTerceiros":[1,12,11,5,10,15,9]
  }
]</pre>

* id: id da classificação (long)
* nome: nome da classificação (String)
* idsTerceiros: ids dos terceiros inclusos na classificação (array) [Vide API de Terceiros]

### Exemplo de uso 
* https://www.vpsa.com.br/api/classificacao-clientes
* https://www.vpsa.com.br/api/classificacao-clientes/1