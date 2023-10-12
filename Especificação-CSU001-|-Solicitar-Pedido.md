|                   | CSU001 - Solicitar Pedido                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------|
| Feito Por         | Vinicius Alves Pedro                                                                         |
| Atores            | Comprador.                                                                                   |
| Sumário           | Realiza solicitação de produtos.                                                             |
| Pré-Condições     | Não há Pré-Condições|
| Pós Condições     | O sistema armazena os dados da compra.                                                       |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                                |
| Ponto de Extensão | Não existe ponto de extensão.                                                                |

## Fluxo Principal:
```
1. O comprador solicita os mercados próximos a uma localização desejada.
2. O sistema exibe os mercados próximos.
3. O comprador seleciona um mercado.
4. O sistema exibe a lista de produtos do mercado.
5. O comprador seleciona o produto desejado.
6. O sistema exibe o detalhamento do produto.
7. O comprador seleciona o produto e sua respectiva quantidade.
8. O sistema exibe a lista de produtos no carrinho.
9. O comprador confirma a lista de produtos selecionados.
10. O sistema exibe os detalhes do pedido, sendo estes: Localização de entrega; Produtos; e Valor da Compra.
11. O comprador confirma o pedido.
12. O sistema notifica o comprador de que foi registrado o pedido.
```

## Fluxo Alternativo:
```
9b. O comprador não confirma a lista de produtos selecionados.
9b1. Retorna ao passo 4. do fluxo principal.
```
