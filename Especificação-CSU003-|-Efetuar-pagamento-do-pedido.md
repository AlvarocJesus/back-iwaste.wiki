|                   | CSU003 - Efetuar Pagamento do Pedido                                          |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito Por         | Vinicius Alves Pedro                                                          |
| Atores            | Comprador, Gateway de Pagamento.                                              |
| Sumário           | Comprador conclui o pagamento do pedido.                                      |
| Pré-Requisitos    | Não existe Pré-Requisitos.                                                    |
| Pós Condições     | Não existe Pós Condições.                                                     |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                 |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. Após confirmar o pedido, o sistema exibe a forma de pagamento padrão.
2. O comprador seleciona a forma de pagamento.
3. O sistema envia os dados para o Gateway de pagamento.
4. O pagamento é aprovado pelo Gateway de pagamento.
5. O sistema envia o pedido para o mercado.
```

## Fluxo exceção:
```
4b. O pagamento não é aprovado pelo Gateway de pagamento.
4b1. O sistema exibe opções de formas de pagamento.
4b2. Retorna ao passo 2. do fluxo principal.
```