|                   | CSU002 - Acompanhar pedido                                                    |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito por         | Álvaro Coelho Jesus                                                           |
| Atores            | Comprador                                                                     |
| Sumário           | Acompanhamento da atualização do status do pedido                             |
| Pré-Requisitos    | Aprovação do pagamento do pedido                                              |
| Pós Condições     | Não existe pós condições                                                      |
| Ponto de Inclusão | Não existe ponto de inclusão                                                  |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. Após a aprovação do pagamento do pedido
2. Sistema envia o pedido para o mercado, com o status de aguardando aprovação do pedido
2. O comprador acompanha a atualização do status do seu pedido
3. Após o mercado atualizar o status para "pedido enviado para entrega"
4. Iwaste notifica o comprador que o pedido foi saiu para a entrega.
5. Comprador monitora localização do seu pedido.
```

## Fluxo exceção:
```
1. O mercado não aprova o pedido do comprador.
2. O comprador escolhe outro mercado para realizar sua compra.
```