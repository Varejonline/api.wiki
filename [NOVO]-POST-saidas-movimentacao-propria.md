### URL

POST https://www.vpsa.com.br/apps/api/saidas/movimentacao-propria

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **dataEmissao:** data de emissão da saída (string)
* **idOperacao:** id da operação da saída (long)
vide https://github.com/VPSA/api/wiki/%5BNOVO%5D-Opera%C3%A7%C3%B5es-de-Sa%C3%ADda-Mov.-Pr%C3%B3pria
* **idEntidade:** id da entidade utlizada (long)
* **idTerceiro:** id do terceiro utlizado (long)
* **idContaDebito:** id da conta de débito utilizada na saída (long)
* **observacao:** observações da saída (string)
* **produtos:** lista de produtos da saída, cada uma contendo:
   * **idProduto:** id do produto (long)
   * **quantidade:** quantidade do item (decimal)
   * **valor:** valor unitário do item da saída (decimal)

### Retorno

Sucesso:
* HTTP STATUS 201 – CREATED
* Body: id da saída gerada

Requisição inválida: 
* HTTP STATUS 400 – BAD REQUEST
* Body: mensagem de erro

### Exemplo

POST https://www.vpsa.com.br/apps/api/saidas/movimentacao-propria

'Content-Type'='application/json'
<pre>
{
   "dataEmissao": "01-02-2015",
   "idOperacao": 1,
   "idEntidade": 2,
   "idTerceiro": 3,
   "idContaDebito": 6,
   "observacao": "Ref. 001",
   "produtos": [
      {
         "idProduto": 5,
         "quantidade": 10,
         "valor": 10
      }
   ]
}
</pre>