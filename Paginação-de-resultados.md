Todos os serviços que retornam listas são paginados. Esta função é controlada por meio de dois parâmetros:
* **inicio:** posição do primeiro registro desejado. A posição 0 representa o primeiro registro existente.
* **quantidade:** número máximo de registros que se deseja receber. O valor máximo deste parâmetro é 100.

Por padrão, se não forem informados os parâmetros de paginação, o VPSA assumirá os seguintes valores:
* **inicio:** 0 (primeiro registro da lista)
* **quantidade:** 100 (quantidade máxima aceita)

## Exemplos de uso
_Busca da primeira página_
```
https://www.vpsa.com.br/apps/api/produtos/?inicio=0&quantidade=10
```

>Essa busca trará os 10 primeiros produtos.

_Busca da segunda página_

```
https://www.vpsa.com.br/apps/api/produtos/?inicio=10&quantidade=10
```

>Essa busca trará 10 produtos, pulando os 10 primeiros.


_Busca da última página_

```
https://www.vpsa.com.br/apps/api/produtos/?inicio=20&quantidade=10
```

>Supondo que existam apenas 28 produtos, essa busca trará 8 produtos, pulando os 20 primeiros.

_Busca sem informar parâmetros_

```
https://www.vpsa.com.br/apps/api/produtos
```

>Como não foram informados os parâmetros de paginação, o VPSA assumirá os valores padrão: inicio = 0 e quantidade = 100.