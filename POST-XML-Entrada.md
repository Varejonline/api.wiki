Endpoint utilizado para disponibilizar no Varejonline o XML para recebimentos de entradas via XML.

### URL

POST https://integrador.varejonline.com.br/apps/api/recebimentos

### Parâmetros

Envie um JSON no corpo da requisição, contendo:
* **arquivo:** byte array do xml (byte[])

### Retorno

Sucesso:
* HTTP STATUS 201

Requisição inválida: 
* HTTP STATUS 500

### Exemplo

POST https://integrador.varejonline.com.br/apps/api/recebimentos

'Content-Type'='application/json'
<pre>
{
   "arquivo" : [60, 110, 102, 101, 80, 114, ..., 62]
}
</pre>

Exemplo de Envio:

<pre>
public static void sendXml(byte[] xml) throws Exception {

    HttpPost httpPost = new HttpPost(new URL("https://integrador.varejonline.com.br/apps/api/recebimentos/xml?token=TOKEN_USER").toURI());

    String postObj = "{ \"arquivo\" : " + Arrays.toString(xml) + " }"; 
		
    StringEntity object = new StringEntity(postObj);
		
    httpPost.addHeader("Content-Type", "application/json");
    httpPost.setEntity(object);

    new ContentEncodingHttpClient().execute(httpPost);
}
</pre>