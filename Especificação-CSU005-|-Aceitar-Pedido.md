|                   | CSU004 - Aceitar Pedido                                                       |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito Por         | Vinicius Alves Pedro                                                          |
| Atores            | Mercado.                                                                      |
| Sumário           | Mercado aceita o pedido do comprador.                                         |
| Pré-Requisitos    | Comprador ter efetuado um pedido.                                             |
| Pós Condições     | Sistema registra o status do pedido.                                          |

## Fluxo Principal:
```
1. O Mercado solicita lista de pedidos a serem aceitos. 
2. O Sistema exibe lista de pedidos a serem aceitos.
3. O Mercado solicita detalhes de um pedido.
4. O Sistema exibe: Local a ser entregue, data e hora do pedido, produtos e suas respectivas quantidades.
5. O Mercado confirma pedido.
6. O sistema notifica o mercado que o status do pedido foi registrado.
```

## Fluxo alternativo:
```
5b. O Mercado solicita negociação com o comprador.
5b1. O Sistema solicita mensagem do Mercado a enviar ao comprador. 
5b2. O Mercado descreve sua negociação.
5b3. O Sistema notifica o Mercado que a solicitação de negociação foi enviada.
5b4. Retorna ao passo 3 do Fluxo Principal.
```

## Fluxo exceção:
```
5b. O Mercado não confirma o pedido.
5b1. Retorna ao passo 6 do Fluxo Principal.
```