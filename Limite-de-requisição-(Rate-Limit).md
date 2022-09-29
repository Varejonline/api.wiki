Nossos servidores de integração possuem uma política de aceitação de solicitações externas para evitar a exaustão de processamento que é finita, fornecendo um uptime maior à todos os nossos parceiros e clientes. Desta forma temos algumas regras que são definidas por IP e levam em conta todos os requests realizados à qualquer endpoint (i.e, essa limitação não é por cada rota, então deve-se levar em considerações todos os endpoints solicitados no tempo limitado).


***


**A regra atual da Varejonline para Rate Limit é de:**

60 requests a cada 2 segundos, por IP.

Caso isto excedido, o ip será bloqueado por um período de 15 segundos e você receberá a resposta **429 too many requests**.

