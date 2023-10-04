|                   | CSU002 - Pedido de Compra                                                     |
| ----------------- | ----------------------------------------------------------------------------- |
| Atores            | Comprador.                                                          |
| Sumário           | Realiza solicitação de produtos.                                                  |
| Pré-Condições    | O sistema deve exibir a busca por mercados próximos, e por produtos desejados pelo comprador.          |
| Pós-Condições     | O sistema armazena os dados da compra. |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                  |
| Ponto de Extensão | Não existe ponto de extensão.                                                  |

## Fluxo Principal:
```
1. O comprador informa sua localização.
2. O sistema exibe mercados próximos.
3. O comprador busca pelos produtos desejados.
4. O sistema exibe os produtos e a quantidade disponível. 
5. O comprador confirma a compra.
```

## Fluxo de Exceção:
```
5b. O comprador não confirma a compra.
5b1. Retorna ao passo 3. do fluxo principal.
```
