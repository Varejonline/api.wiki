### URLs

GET https://www.vpsa.com.br/apps/api/reducoes-z

GET https://www.vpsa.com.br/apps/api/reducoes-z/:id

### Parâmetros

* **inicio:** [veja o filtro de paginação] (Paginação de resultados)
* **quantidade:** [veja o filtro de paginação] (Paginação de resultados)
* **desde:** [veja o filtro de paginação] (Paginação de resultados)
* **ate:** [veja o filtro de paginação] (Paginação de resultados)

###Retorno 

* **id:** id da redução z(long)
* **coo:** Número COO (Contador de Ordem de Operação) obtido na redução Z (long)
* **crz:** Número COO (Contador de Redução Z) obtido na redução Z(long)
* **dataMovimento:** data de movimento da redução Z
* **dataEmissao:** data de emissão da redução Z
* **dataReducaoZ:** data da  redução Z
* **vendaBrutaDiaria:** valor da venda Bruta Diária realizada para o movimento da redução Z
* **numeroSerieECF:** indica se a grade de produtos é a que está sendo utilizada atualmente (boleano)
 * **detalhesReducaoZ:** lista com os detalhes da reducaoZ
		* **codigo:** código informado do valor para o atributo (string)
		* **valorAcumulado:** nome informado do valor para o atributo (string)

### Exemplo

GET https://www.vpsa.com.br/apps/api/reducoes-z

<pre>
[
   {
      "id":16,
      "coo":9986,
      "crz":102,
      "dataMovimento":"24/09/2013"
      "dataEmissao":"24/09/2013 19:42:55",
      "dataReducaoZ":"24/09/2013",
      "vendaBrutaDiaria":9842.55,
      "numeroSerieECF":4286795094356,
      "detalhesReducaoZ":[
         {
            "codigo": "01T1800",
            "valorAcumulado":892.42
         },
         {
            "codigo":"02T1200",
            "valorAcumulado":455.11
         }
      ]
   }
]
</pre>