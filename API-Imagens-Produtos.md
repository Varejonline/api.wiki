Envio de fotos de produtos em lote. Os arquivos vão **direto para o armazenamento (Amazon S3)**: a API recebe e devolve apenas JSON pequeno. O mesmo fluxo serve para uma única imagem ou para cargas com milhares delas.

* [Como funciona](#como-funciona)
* [Identificação do produto](#identificação-do-produto)
* [1. Pedir as URLs de envio](#1-pedir-as-urls-de-envio)
* [2. Enviar os arquivos](#2-enviar-os-arquivos)
* [3. Confirmar as imagens](#3-confirmar-as-imagens)
* [Consultar imagens pendentes](#consultar-imagens-pendentes)
* [Alterar ou remover fotos](#alterar-ou-remover-fotos)
* [Limites](#limites)
* [Perguntas frequentes](#perguntas-frequentes)

# Como funciona

| Passo | Chamada | O que acontece |
|---|---|---|
| 1 | `POST /produtos/imagens/upload-urls` | Você informa os produtos, o tipo e o tamanho de cada imagem. A API devolve uma `chave` e uma `uploadUrl` por imagem |
| 2 | `PUT <uploadUrl>` | Você envia o arquivo direto para a URL recebida |
| 3 | `POST /produtos/imagens/confirmar` | Você informa as chaves enviadas. As fotos são vinculadas aos produtos |

**A imagem só aparece no produto depois do passo 3.**

A autenticação é a mesma das demais APIs. O envio do passo 2 é a exceção: ele usa somente a URL e os cabeçalhos recebidos, **sem o token**.

# Identificação do produto

O objeto `produto` aceita um dos campos abaixo. Quando mais de um é informado, vale a ordem da tabela.

| Campo | Tipo | Observação |
|---|---|---|
| `id` | long | Encontra o produto mesmo que esteja inativo |
| `codigoSistema` | string | Somente produto ativo |
| `codigoBarras` | string | Somente produto ativo |
| `codigoInterno` | string | Somente produto ativo |

Produto excluído nunca é encontrado.

Nas respostas, o objeto `produto` volta com `id`, `codigoSistema`, `codigoInterno`, `codigoBarras` e `descricao`. Quando o produto não é encontrado, volta o objeto que você enviou.

# 1. Pedir as URLs de envio

## URL

`POST https://integrador.varejonline.com.br/apps/api/produtos/imagens/upload-urls`

## Parâmetros

Envie um JSON no corpo da requisição, contendo:

* **itens**: lista de produtos, de 1 a 100 (lista) (obrigatório)
  * **produto**: identificação do produto (objeto) (obrigatório)
  * **imagens**: imagens que serão enviadas para o produto (lista) (obrigatório)
    * **contentType**: `image/jpeg`, `image/png`, `image/webp` ou `image/gif` (string) (obrigatório)
    * **tamanho**: tamanho **exato** do arquivo em bytes, de 1 a 5242880, ou seja, 5 MB (long) (obrigatório)
    * **referencia**: texto livre para você identificar o arquivo, como o nome dele, com até 255 caracteres. Volta na resposta (string) (opcional)

## Exemplo

```json
{
  "itens": [
    {
      "produto": { "codigoSistema": "0001.0001" },
      "imagens": [
        { "referencia": "camiseta-frente.jpg", "contentType": "image/jpeg", "tamanho": 523400 },
        { "referencia": "camiseta-costas.png", "contentType": "image/png", "tamanho": 812000 }
      ]
    },
    {
      "produto": { "codigoBarras": "7891234567890" },
      "imagens": [
        { "referencia": "bone.bmp", "contentType": "image/bmp", "tamanho": 90000 }
      ]
    }
  ]
}
```

## Retorno

A resposta é `200`, com um item para cada item enviado, **na mesma ordem**.

* **itens**: resultado por produto (lista)
  * **produto**: produto do item (objeto)
  * **sucesso**: indica se as URLs do item foram geradas (boolean)
  * **mensagem**: motivo da falha, quando `sucesso` é `false` (string)
  * **imagens**: dados de envio, quando `sucesso` é `true` (lista)
    * **referencia**: a referência informada (string)
    * **chave**: identificador da imagem. **Guarde**: é usado na confirmação (string)
    * **uploadUrl**: endereço para enviar o arquivo (string)
    * **headers**: cabeçalhos que devem ser enviados junto com o arquivo (objeto)
    * **expiraEm**: até quando a URL aceita o envio, no formato `dd-MM-yyyy HH:mm:ss`, horário de Brasília (string)

```json
{
  "itens": [
    {
      "produto": { "id": 123, "codigoSistema": "0001.0001", "descricao": "CAMISETA" },
      "sucesso": true,
      "imagens": [
        {
          "referencia": "camiseta-frente.jpg",
          "chave": "upload-pendente/100/123/5f0c2b1e.jpg",
          "uploadUrl": "https://uploader-vpsa-store.s3.sa-east-1.amazonaws.com/upload-pendente/100/123/5f0c2b1e.jpg?X-Amz-...",
          "headers": { "Content-Type": "image/jpeg" },
          "expiraEm": "11-12-2026 15:30:00"
        },
        {
          "referencia": "camiseta-costas.png",
          "chave": "upload-pendente/100/123/a81d9c40.png",
          "uploadUrl": "https://uploader-vpsa-store.s3.sa-east-1.amazonaws.com/upload-pendente/100/123/a81d9c40.png?X-Amz-...",
          "headers": { "Content-Type": "image/png" },
          "expiraEm": "11-12-2026 15:30:00"
        }
      ]
    },
    {
      "produto": { "id": 456, "codigoBarras": "7891234567890", "descricao": "BONE" },
      "sucesso": false,
      "mensagem": "Tipo image/bmp não suportado. Use image/jpeg, image/png, image/webp ou image/gif."
    }
  ]
}
```

Uma imagem inválida faz o item inteiro daquele produto falhar. Os demais produtos seguem normalmente.

# 2. Enviar os arquivos

Para cada imagem, envie o conteúdo do arquivo para a `uploadUrl`, com o método `PUT` e os cabeçalhos recebidos em `headers`.

```
PUT <uploadUrl>
Content-Type: image/jpeg
Content-Length: 523400

<conteúdo do arquivo>
```

Com cURL:

```bash
curl -X PUT -H "Content-Type: image/jpeg" --data-binary @camiseta-frente.jpg "<uploadUrl>"
```

| Retorno | Significado |
|---|---|
| `200` | Arquivo recebido |
| `403` | URL vencida, ou tipo ou tamanho diferente do informado no passo 1 |

* A URL vale **30 minutos**. Depois disso, peça uma nova no passo 1.
* O tamanho precisa ser **exatamente** o declarado.
* Não envie o token de autenticação nessa chamada.
* Envie o arquivo puro no corpo, sem `multipart/form-data` e sem Base64.
* Os envios podem ser feitos em paralelo.

# 3. Confirmar as imagens

## URL

`POST https://integrador.varejonline.com.br/apps/api/produtos/imagens/confirmar`

## Parâmetros

* **itens**: lista de produtos, de 1 a 100, com até 200 imagens no total (lista) (obrigatório)
  * **produto**: identificação do produto (objeto) (obrigatório)
  * **imagens**: chaves recebidas no passo 1 para esse produto (lista - string) (obrigatório)
  * **replicarGrade**: se `true`, adiciona as imagens também a todos os SKUs da grade do produto (boolean) (opcional, padrão: `false`)

## Exemplo

```json
{
  "itens": [
    {
      "produto": { "codigoSistema": "0001.0001" },
      "replicarGrade": false,
      "imagens": [
        "upload-pendente/100/123/5f0c2b1e.jpg",
        "upload-pendente/100/123/a81d9c40.png"
      ]
    }
  ]
}
```

## Retorno

* **itens**: resultado por produto (lista)
  * **produto**: produto do item (objeto)
  * **sucesso**: `true` quando ao menos uma imagem do item foi confirmada (boolean)
  * **mensagem**: motivo da falha do item (string)
  * **urlsFotosProduto**: todas as fotos do produto após a confirmação (lista - string)
  * **imagens**: resultado por imagem (lista)
    * **chave**: a chave informada (string)
    * **sucesso**: indica se a imagem foi confirmada (boolean)
    * **url**: endereço definitivo da foto (string)
    * **mensagem**: motivo da falha (string)

```json
{
  "itens": [
    {
      "produto": { "id": 123, "codigoSistema": "0001.0001", "descricao": "CAMISETA" },
      "sucesso": true,
      "urlsFotosProduto": [
        "https://uploader-vpsa-store.s3-sa-east-1.amazonaws.com/100/imagem_produto_123_5f0c2b1e.jpg"
      ],
      "imagens": [
        {
          "chave": "upload-pendente/100/123/5f0c2b1e.jpg",
          "sucesso": true,
          "url": "https://uploader-vpsa-store.s3-sa-east-1.amazonaws.com/100/imagem_produto_123_5f0c2b1e.jpg"
        },
        {
          "chave": "upload-pendente/100/123/a81d9c40.png",
          "sucesso": false,
          "mensagem": "Arquivo não enviado ou expirado."
        }
      ]
    }
  ]
}
```

**Confira sempre o `sucesso` de cada imagem**, e não apenas o do item.

As imagens confirmadas são **acrescentadas** às que o produto já tem. Confirmar de novo uma chave já confirmada devolve o mesmo resultado, sem duplicar a foto, então a chamada pode ser repetida em caso de falha de comunicação.

Confirme logo após o envio. Arquivos enviados e não confirmados são apagados depois de 1 dia.

## Mensagens por imagem

| Mensagem | O que fazer |
|---|---|
| `Arquivo não enviado ou expirado.` | Verifique o passo 2. Se necessário, peça uma nova URL |
| `A imagem não pertence a este produto.` | Use a chave recebida no passo 1 para o mesmo produto |
| `O arquivo enviado não é uma imagem.` | Peça uma nova URL e envie uma imagem |
| `O arquivo enviado excede o tamanho máximo de 5 MB.` | Reduza o arquivo e peça uma nova URL |
| `Não foi possível confirmar a imagem.` | Tente confirmar novamente |

# Consultar imagens pendentes

Lista as imagens que tiveram URL gerada e ainda não foram confirmadas. Útil para retomar uma carga interrompida.

## URL

`GET https://integrador.varejonline.com.br/apps/api/produtos/imagens/pendentes`

## Parâmetros

Todos opcionais:

* **idProduto**, **codigoSistema**, **codigoBarras**, **codigoInterno**: filtra por um produto. Sem nenhum deles, traz as pendentes de todos os produtos
* **somenteValidas**: se `true`, traz apenas as que ainda não venceram (boolean, padrão: `false`)
* **solicitadoDesde**, **solicitadoAte**: período em que a URL foi pedida (string `dd-MM-yyyy` ou `dd-MM-yyyy HH:mm:ss`). Uma data sem hora vale como `00:00:00`, então, para incluir o dia inteiro em `solicitadoAte`, informe `23:59:59`
* **inicio**: Entenda a Coleta Paginada (padrão: `0`)
* **quantidade**: Entenda a Coleta Paginada (padrão e máximo: `300`)

## Exemplo

`GET https://integrador.varejonline.com.br/apps/api/produtos/imagens/pendentes?codigoSistema=0001.0001&somenteValidas=true&inicio=0&quantidade=100`

## Retorno

Lista ordenada da solicitação mais antiga para a mais nova.

* **produto**: produto da imagem (objeto)
* **chave**: identificador da imagem (string)
* **referencia**: referência informada no pedido (string)
* **contentType**: tipo informado (string)
* **tamanho**: tamanho informado, em bytes (long)
* **dataSolicitacao**: quando a URL foi pedida (string `dd-MM-yyyy HH:mm:ss`)
* **expiraEm**: validade da URL (string `dd-MM-yyyy HH:mm:ss`)
* **expirada**: indica se a URL já venceu (boolean)

```json
[
  {
    "produto": { "id": 123, "codigoSistema": "0001.0001", "descricao": "CAMISETA" },
    "chave": "upload-pendente/100/123/a81d9c40.png",
    "referencia": "camiseta-costas.png",
    "contentType": "image/png",
    "tamanho": 812000,
    "dataSolicitacao": "11-12-2026 15:00:00",
    "expiraEm": "11-12-2026 15:30:00",
    "expirada": false
  }
]
```

Sem pendências, o retorno é `[]`. Se o produto do filtro não existir, o retorno é `404`.

Uma imagem expirada não pode mais ser enviada: peça uma nova URL. Se o arquivo chegou a ser enviado antes do vencimento, ainda é possível confirmá-lo dentro de 1 dia.

# Alterar ou remover fotos

A remoção é feita pelo [PUT Produtos](https://github.com/Varejonline/api/wiki/PUT-Produtos), no campo `urlsFotosProduto`:

| Valor enviado | Efeito |
|---|---|
| Campo ausente ou `null` | Mantém as fotos atuais |
| `[]` | Remove todas as fotos |
| Lista de URLs | A lista enviada passa a ser a do produto |

Para remover uma foto, consulte o produto, retire a URL da lista e envie o `PUT` com as restantes.

**Atenção:** as imagens enviadas ao Varejonline que deixarem de ser usadas por qualquer produto são **apagadas definitivamente**. Imagens hospedadas em outros endereços não são apagadas.

No [GET Produtos](https://github.com/Varejonline/api/wiki/GET-Produtos), um produto sem fotos retorna `"urlsFotosProduto": []`.

# Limites

| Chamada | Limite por requisição |
|---|---|
| `upload-urls` | 100 produtos e 2.000 imagens |
| `confirmar` | 100 produtos e 200 imagens |
| `pendentes` | 300 registros por página |
| Cada arquivo | 5 MB, nos formatos JPEG, PNG, WEBP ou GIF |

Em cargas grandes, divida em lotes e confirme cada lote logo após o envio.

## Erros da requisição

Quando o problema está na requisição inteira, nada é processado.

| Status | Mensagem |
|---|---|
| `400` | `Informe ao menos um item em itens.` |
| `400` | `É permitido enviar no máximo 100 itens por requisição.` |
| `400` | `É permitido enviar no máximo 2000 imagens por requisição.` (200 na confirmação) |
| `400` | `O item 1 não possui imagens.` |
| `400` | `Corpo inválido. Envie um objeto JSON com o campo itens.` |
| `502` | `Não foi possível processar as imagens no momento. Tente novamente.` |

# Perguntas frequentes

**Posso enviar a imagem em Base64 no JSON?**
Não. O arquivo vai direto para a `uploadUrl`.

**A API reduz ou converte a imagem?**
Não. O arquivo é armazenado como foi enviado.

**Posso repetir o envio para a mesma URL?**
Sim, enquanto ela não vencer e a imagem não tiver sido confirmada.

**Perdi a resposta da confirmação. E agora?**
Repita a mesma chamada: as fotos já confirmadas não são duplicadas.
