|                   | CSU005 - Aceitar Pedido                                                       |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito Por         | Vinicius Alves Pedro                                                          |
| Atores            | Mercado.                                                                      |
| Sumário           | Mercado aceita o pedido do comprador.                                         |
| Pré-Requisitos    | Comprador ter efetuado um pedido.                                             |
| Pós Condições     | Não existe Pós Condições.                                                     |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                 |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. Mercado recebe pedido do comprador.
2. Analisa a lista de produtos do pedido.
3. Mercado confirma o pedido.
4. Mercado altera o status para "Pedido para separação"
```

## Fluxo alternativo:
```
2b. Produtos da lista de pedido faltando no estoque do mercado.
2b1. Mercado entra em contato com o comprador para uma negociação
3b. Retorna a etapa 3 do fluxo principal.
```

## Fluxo exceção:
```
2b. Mercado sem os produtos da lista do pedido.
3b. Mercado recusa o pedido do comprador.
3b1. Sistema notifica o comprador que seu pedido foi recusado.
```