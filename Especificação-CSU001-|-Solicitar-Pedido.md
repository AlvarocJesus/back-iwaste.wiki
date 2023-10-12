|                   | CSU001 - Solicitar Pedido                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------|
| Feito Por         | Vinicius Alves Pedro                                                                         |
| Atores            | Comprador.                                                                                   |
| Sumário           | Realiza solicitação de produtos.                                                             |
| Pré-Condições     | Não há Pré-Condições                                                                         |
| Pós Condições     | O sistema registra a compra.                                                                 |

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
9. O comprador confirma os produtos no carrinho.
10. O sistema exibe os detalhes do pedido, sendo estes: Localização de entrega; Produtos; e Valor da Compra.
11. O comprador confirma a compra efetuando o pagamento.
12. O sistema registra o pedido, e notifica o comprador de que foi registrado.
13. O sistema envia os dados de pagamento ao Gateway de pagamento.
14. O pagamento é aprovado pelo Gateway de pagamento.
15. O sistema envia a solicitação de pedido ao mercado.
```

## Fluxo Alternativo:
```
8b. O comprador deseja continuar comprando.
8b1. Retorna ao passo 4. do fluxo principal.
```

## Fluxo exceção:
```
14b. O pagamento não é aprovado pelo Gateway de pagamento.
14b1. O sistema exibe opções de formas de pagamento.
14b2. Retorna ao passo 11. do fluxo principal.
```
