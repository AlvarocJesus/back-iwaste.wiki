|                   | CSU002 - Acompanhar pedido                                                    |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito por         | Álvaro Coelho Jesus.                                                          |
| Atores            | Comprador.                                                                    |
| Sumário           | Acompanhamento da atualização do status do pedido.                            |
| Pré-Requisitos    | Gateway de Pagamento aprova pagamento do pedido.                              |
| Pós Condições     | Não existe pós condições.                                                     |

## Fluxo Principal:
```
1. Após a aprovação do pagamento do pedido.
2. Sistema envia o pedido para o mercado, com o status de aguardando aprovação do pedido.
3. O comprador solicita acompanhamento do pedido.
4. Sistema exibe status do pedido.
5. O comprador acompanha a atualização do status do seu pedido.
6. Após o mercado atualizar o status para "pedido enviado para entrega".
7. Iwaste notifica o comprador que o pedido saiu para entrega.
8. Comprador solicita localização do pedido.
9. Sistema exibe localização do pedido.
```

## Fluxo exceção:
```
1. O mercado não aprova o pedido do comprador.
2. O comprador escolhe outro mercado para realizar sua compra.
```