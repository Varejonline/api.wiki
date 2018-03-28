### URLs

> GET https://integrador.varejonline.com.br/apps/api/reducoes-z

> GET https://integrador.varejonline.com.br/apps/api/reducoes-z/:id

### Parâmetros

* **inicio:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **quantidade:** [Entenda a Coleta Paginada](https://github.com/Varejonline/api/wiki/Paginação-de-resultados)
* **desde:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **ate:** [Veja o Filtro de Datas](https://github.com/Varejonline/api/wiki/Filtro-de-Datas)
* **alteradoApos:** [Entenda a Coleta de Alterações](https://github.com/Varejonline/api/wiki/Filtro-de-Data-Alteração)

### Retorno 

Sucesso:
* **id:** id da redução z(long)
* **ativo:** indica se a redução z é válida(boolean)
* **dataAlteracao:** última data de alteração da redução z, no formato dd-mm-aaaa hh:mi:ss (string)
* **dataCriacao:** data de criação da redução z, no formato dd-mm-aaaa hh:mi:ss 
* **dataMovimento:** data do movimento, no formato dd-mm-aaaa hh:mi:ss 
* **dataReducaoZ:** data da redução z, no formato dd-mm-aaaa hh:mi:ss 
* **coo:** cco (string)
* **crz:** crz (string)
* **cro:** cro (string)
* **numeroSequencialECF:** número sequencial do ECF (string)
* **totalizadorGeral:** totalizador geral da redução (decimal)
* **cancelamentoICMS:** totalizador do cancelamento de ICMS (decimal)
* **descontoICMS:** totalizador do desconto de ICMS (decimal)
* **acrescimoICMS :** totalizador do acrescimo de ICMS (decimal)
* **totalISS:** totalizador do total de ISSQN (decimal)
* **cancelamentoISS:** totalizador do cancelamento de ISSQN (decimal)
* **descontoISS:** totalizador do desconto de ISSQN (string)
* **acrescimoISS:** totalizador do acrescimo de ISSQN (string)
* **vendaBrutaDiaria:** venda bruta diária (decimal)
* **numeroSerieECF:** número de série ECF (string)
* **totalizadores:** lista de totalizadores, contendo:
   * **codigo:** código do totalizador(string) [veja os códigos de totalizadores] (Totalizadores-Reducao-Z)
   * **valorAcumulado:** valor acumulado(decimal)

Falha:
* **codigoErro:** Código de erro retornado pela aplicação (string)
* **descricaoErro:** Descrição do erro (string)

### Exemplo

> GET https://integrador.varejonline.com.br/apps/api/reducoes-z

```javascript
[
   {
      "id":1,
      "ativo":true,
      "dataCriacao":"09-10-2013 19:13:16",
      "dataEmissao":"09-10-2013 00:00:00",
      "coo":"177676",
      "crz":"154353",
      "cro":"254356"
      "dataMovimento":"09-10-2013 00:00:00",
      "horaEmissao":"12:00",
      "totalizadorGeral": "30482.99",
      "descontoICMS":0,
      "cancelamentoICMS":0,
      "descontoICMS":0,
      "acrescimoICMS ":0,
      "totalISS":0,
      "cancelamentoISS":0,
      "descontoISS":0,
      "acrescimoISS ":0,
      "vendaBrutaDiaria":10,
      "dataReducaoZ":"09-10-2013 19:13:16",
      "numeroSerieECF":"123",
      "totalizadores":[
         {
            "codigo":"N1",
            "valorAcumulado":100
         }
      ],
      "dataAlteracao":"09-10-2013 19:13:16",
      "numeroSequencialECF": "123456789" 
   }
]
```