
> POST https://integrador.varejonline.com.br/apps/api/acoes-promocionais

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **nome:** (String)
* **localizador:**  (String)
* **objetivo:**  EXPERIMENTACAO_NOVO_PRODUTO_SERVICO, ELEVAR_VENDAS_CURTO_PRAZO, BAIXAR_EXCESSO_ESTOQUE, LIQUIDAR_ESTOQUE_OBSOLETO, 		ENFATIZAR_INOVACOES_NOVIDADES, ESTIMULAR_NOVOS_CANAIS_VENDA, ESTIMULAR_CONVENIOS_TERCEIROS,

* **vigenciaInicial:** (string dd-MM-yyyy)
* **vigenciaFinal:**  (string dd-MM-yyyy)
* **considerarTodoEstoque:**  (boolean)
* **entidades:** ()
* **ativa :** id da remessa (long) (opcional)
* **motivoDesconto:** (string) (opcional)
* **franquias:** ()
* **regra:** ()
  * **--:** todo  ()
* **item:** ()
  * **--:** todo  ()
* **combinacoes:** ()
  * **--:** todo ()
