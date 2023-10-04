|                   | CSU003 - Acompanha pedido                                                     |
| ----------------- | ----------------------------------------------------------------------------- |
| Atores            | Comprador                                                                     |
| Sumário           | Acompanhamento do trajeto da entrega do pedido                                |
| Pré-Requisitos    | Liberação do pedido por meio do mercado                                       |
| Pós Condições     | Não existe pós condições                                                      |
| Ponto de Inclusão | Não existe ponto de inclusão                                                  |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. Mercado após finalizar a separação do pedido, sinaliza ao Iwaste que o pedido foi enviado para a entrega.
2. Iwaste notifica o comprador que o pedido foi enviado para a entrega.
3. Comprador monitora localização do seu pedido.
```

## Fluxo alternativo:
```
1. Mercado após finalizar a separação do pedido, sinaliza ao Iwaste que o pedido foi enviado para a entrega.
2. Iwaste notifica o comprador que o pedido foi enviado para a entrega.
3. Comprador não consegue monitorar a localização do seu pedido.
```

## Fluxo incorreto:
```
1. Mercado após finalizar a separação do pedido, não notifica que o pedido saiu para a entrega.
2. Iwaste não consegue notificar o comprador que seu pedido saiu para a entrega.
3. Comprador não monitora a localização do seu pedido, mas recebe ele em casa.
```