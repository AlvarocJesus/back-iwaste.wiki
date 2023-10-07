|                   | CSU001 - Solicitar Pedido                                                                    |
| Feito Por          | Vinicius Alves Pedro                                                                         |
| ----------------- | ---------------------------------------------------------------------------------------------|
| Atores            | Comprador.                                                                                   |
| Sumário           | Realiza solicitação de produtos.                                                             |
| Pré-Condições     | O sistema deve exibir a busca por mercados próximos, e por produtos desejados pelo comprador.|
| Pós Condições     | O sistema armazena os dados da compra.                                                       |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                                |
| Ponto de Extensão | Não existe ponto de extensão.                                                                |

## Fluxo Principal:
```
1. O comprador informa sua localização.
2. O sistema exibe mercados próximos.
3. O comprador escolhe o mercado que irá solicitar os produtos.
4. O comprador busca pelos produtos desejados.
5. O sistema exibe os produtos e a quantidade disponível. 
6. O comprador seleciona os produtos e suas respectivas quantidades.
7. O comprador confirma a compra.
```

## Fluxo de Exceção:
```
7b. O comprador não confirma a compra.
7b1. Retorna ao passo 4. do fluxo principal.
```
