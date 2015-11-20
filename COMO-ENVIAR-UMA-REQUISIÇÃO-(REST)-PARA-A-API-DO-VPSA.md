Esse tutorial é um passo-a-passo para demonstrar como enviar requisições diretamente para a API do Varejonline.
É muito interessante executar esses passos para desacoplar algum problema que possa ocorrer em alguma aplicação
que estiver consumindo recursos da API do Varejonline. Utilizando o Firefox (Navegador de Internet) e o REST Client (Plugin REST para Firefox) 
é possível simular as requisições que devem ser realizadas pela aplicação. Maiores informações sobre o padrão REST: http://pt.wikipedia.org/wiki/REST.

## PROCEDIMENTO
1. Instalar o Firefox (https://addons.mozilla.org/pt-br/firefox/addon/restclient).

2. Instalar o plugin Restclient do Firefox (https://addons.mozilla.org/En-us/firefox/addon/restclient).

3. Abrir o plugin Restclient.
![dfsdf](https://github.com/Varejonline/api/blob/master/images/1.jpg)

4. Visualização padrão do plugin Restclient.
2.jpg

5. Antes de enviar a requisição para a API do Varejonline é necessário realizar algumas configurações.
	A. Definir o Header da chamada. 3.jpg
	B. Definir o médoto da requisição. 
	   POST - Para inserir dados no Varejonline. 4.jpg
	   PUT - Para atualizar dados no Varejonline.
	   GET - Para consultar dados no Varejonline.	   
	C. Definir a URL do serviço. 4.jpg
	   O tutorial está monstrando um exemplo para inserir (POST) um novo terceiro no Varejonline.
	   Maiores informações em: https://github.com/Varejonline/api/wiki.
	D. Definir o corpo (body) em formato JSON da mensagem que será enviada. 4.jpg	    
	   Maiores informações em: http://www.json.org.
	
6. Executar a requisição clicando no botão SEND.