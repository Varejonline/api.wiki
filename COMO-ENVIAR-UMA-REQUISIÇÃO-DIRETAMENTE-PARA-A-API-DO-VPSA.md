Esse tutorial é um passo-a-passo para demonstrar como enviar requisições diretamente para a API do VPSA.
É muito interessante executar esses passos para desacoplar algum problema que possa ocorrer em alguma aplicação
que estiver consumindo recursos da API do VPSA. Utilizando o Firefox (Navegador de Internet) e o REST Client (Plugin REST para Firefox) 
é possível simular as requisições que devem ser realizadas pela aplicação. Maiores informações sobre o padrão REST: http://pt.wikipedia.org/wiki/REST.

## PROCEDIMENTO
1. Instalar o Firefox 
 https://addons.mozilla.org/pt-br/firefox/addon/restclient.

2. Instalar o plugin Restclient do Firefox
 https://addons.mozilla.org/En-us/firefox/addon/restclient.

3. Abrir o plugin Restclient.

![teste](https://raw.github.com/VPSA/api/master/images/1.jpg)


4. Visualização padrão do plugin Restclient.

![teste](https://raw.github.com/VPSA/api/master/images/2.jpg)


5. Antes de enviar a requisição para a API do VPSA é necessário realizar algumas configurações.
	A. Definir o Header da chamada.
	B. Definir o médoto da requisição. 
	   POST - Para inserir dados no VPSA.
	   PUT - Para atualizar dados no VPSA.
	   GET - Para consultar dados no VPSA.	   
	C. Definir a URL do serviço.
	   O tutorial está monstrando um exemplo para inserir (POST) um novo terceiro no VPSA.
	   Maiores informações em: https://github.com/VPSA/api/wiki.
	D. Definir o corpo (body) em formato JSON da mensagem que será enviada. 4.jpg	    
	   Maiores informações em: http://www.json.org.
	   

	   ![Definir o Header da chamada](https://raw.github.com/VPSA/api/master/images/3.jpg)

	   ![Definir a URL do serviço](https://raw.github.com/VPSA/api/master/images/4.jpg)
	

6. Executar a requisição clicando no botão "SEND".