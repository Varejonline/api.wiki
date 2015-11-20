Esse tutorial é um passo-a-passo para demonstrar como enviar requisições diretamente do navegador para a API do Varejonline.

É muito interessante executar esses passos para para investigar possíveis problemas encontrados e isolar quaisquer problemas nas API ou na aplicação desenvolvida que estiver consumindo recursos da API do Varejonline. 

Utilizando o Firefox (Navegador de Internet) e o REST Client (Plugin REST para Firefox) é possível simular as requisições que devem ser enviadas da aplicação para o Varejonline. Maiores informações sobre o padrão REST:

http://pt.wikipedia.org/wiki/REST

## PROCEDIMENTO
###1. Instalar o Firefox e o plugin Restclient do Firefox
 https://addons.mozilla.org/pt-br/firefox/addon/restclient

 https://addons.mozilla.org/En-us/firefox/addon/restclient

###2. Abrir o plugin Restclient dentro do Firefox

![](https://raw.github.com/Varejonline/api/master/images/7.jpg)


###4. Interface padrão do plugin Restclient no Firefox

![](https://raw.github.com/Varejonline/api/master/images/2.jpg)


###5. Antes de enviar a requisição para a API do Varejonline é necessário realizar algumas configurações<br/>
* 	**A.** Definir o Content-Type da requisção.<br/>	   

	   ![](https://raw.github.com/Varejonline/api/master/images/3.jpg)

* 	**B.** Definir o médoto da requisição.<br/>
 	   POST - Para inserir dados no Varejonline.<br/>
 	   PUT - Para atualizar dados no Varejonline.<br/>
 	   GET - Para consultar dados no Varejonline.<br/>
* 	**C.** Definir a URL do serviço.<br/>
 	   O exemplo abaixo demonstra a inserção (POST) de um novo terceiro no Varejonline.<br/>
 	   Maiores informações em: https://github.com/Varejonline/api/wiki.<br/>
* 	**D.** Definir o corpo (body) em formato JSON da mensagem que será enviada.<br/>
           Obs.: É necessário adicionar um CPF/CNPJ válido.
 	   Maiores informações em: http://www.json.org.<br/>

	   ![](https://raw.github.com/Varejonline/api/master/images/4.jpg)
	

###6. Executar a requisição clicando no botão "SEND"<br/>
Em caso de sucesso a requisição irá retorna o id do terceiro. Em casos de falha um erro será apresentado. <br/>

![](https://raw.github.com/Varejonline/api/master/images/8.jpg)