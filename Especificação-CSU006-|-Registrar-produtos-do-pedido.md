|                   | CSU006 - Registrar Produtos do Pedido                                         |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito por         | Álvaro Coelho Jesus                                                           |
| Atores            | Mercado.                                                                      |
| Sumário           | Mercado registra os produtos do pedido.                                       |
| Pré-Requisitos    | Pedido ter sido aceito pelo mercado.                                          |
| Pós Condições     | Não existe Pós Condições.                                                     |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                 |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. Mercado utiliza a lista de produtos do pedido para realizar a separação manual dos produtos.
2. Mercado registra os produtos que já foram separados.
3. Mercado atualiza o status do pedido para "Pedido enviado para entrega"
```

## Fluxo exceção:
```
2b. Mercado registra os produtos, porém alguns estão faltantes.
2b1. Mercado entra em contato com o comprador para realizar a negociação de troca.
2b2. Retorna para a etapa 3 do processo.
```