### URL

GET https://www.vpsa.com.br/apps/api/previsoes

### Parâmetros

* **desde:** OBRIGATÓRIO [veja o filtro de datas] (Filtro-de-Datas)
* **ate:** OBRIGATÓRIO [veja o filtro de datas] (Filtro-de-Datas)
* **entidades:** [veja como funciona este filtro] (Filtro-de-Entidades)

### Retorno

* **idTerceiro:** id do relacionado à previsão (long)
* **idEntidade:** id da entidade à qual a previsão pertence (long)
* **valor:** valor da previsão (decimal)
* **data:** data da previsão (string)
* **tipoDocumento:** tipo de documento da previsão (string)
* **realizada:** indica se esta previsão foi realizada (boolean)

### Exemplo

GET https://www.vpsa.com.br/apps/api/previsoes?desde=01-01-2013&ate=30-04-2013

<pre>
[
   {
      "idTerceiro":46,
      "idEntidade":7,
      "valor":4500.0,
      "data":"20-02-2013",
      "tipoDocumento":"NOTA FISCAL",
      "realizada":false
   }
]
</pre>