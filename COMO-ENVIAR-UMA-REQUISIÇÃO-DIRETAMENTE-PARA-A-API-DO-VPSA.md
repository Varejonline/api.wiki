Esse tutorial é um passo-a-passo para demonstrar como enviar requisições diretamente para a API do VPSA.
É muito interessante executar esses passos para desacoplar algum problema que possa ocorrer em alguma aplicação
que estiver consumindo recursos da API do VPSA. Utilizando o Firefox (Navegador de Internet) e o REST Client (Plugin REST para Firefox) 
é possível simular as requisições que devem ser realizadas pela aplicação. Maiores informações sobre o padrão REST: http://pt.wikipedia.org/wiki/REST.

## PROCEDIMENTO
###1. Instalar o Firefox 
 https://addons.mozilla.org/pt-br/firefox/addon/restclient.

###2. Instalar o plugin Restclient do Firefox
 https://addons.mozilla.org/En-us/firefox/addon/restclient.

###3. Abrir o plugin Restclient

![teste](https://raw.github.com/VPSA/api/master/images/1.jpg|center)


###4. Visualização padrão do plugin Restclient

![testsdfsdfsdfdsfsdfsdfe](https://raw.github.com/VPSA/api/master/images/2.jpg)


###5. Antes de enviar a requisição para a API do VPSA é necessário realizar algumas configurações<br/>
* 	**A.** Definir o Header da chamada.<br/>	   

	   ![Definir o Header da chamada](https://raw.github.com/VPSA/api/master/images/3.jpg)

* 	**B.** Definir o médoto da requisição.<br/>
 	   POST - Para inserir dados no VPSA.<br/>
 	   PUT - Para atualizar dados no VPSA.<br/>
 	   GET - Para consultar dados no VPSA.<br/>
* 	**C.** Definir a URL do serviço.<br/>
 	   O tutorial está monstrando um exemplo para inserir (POST) um novo terceiro no VPSA.<br/>
 	   Maiores informações em: https://github.com/VPSA/api/wiki.<br/>
* 	**D.** Definir o corpo (body) em formato JSON da mensagem que será enviada.<br/>
           Obs.: É necessário adicionar um CPF/CNPJ válido.
 	   Maiores informações em: http://www.json.org.<br/>

	   ![Definir a URL do serviço](https://raw.github.com/VPSA/api/master/images/4.jpg)
	

###6. Executar a requisição clicando no botão "SEND"<br/>