|                | CSU005 - Registrar Produtos do Pedido                              |
| -------------- | ------------------------------------------------------------------ |
| Feito por      | Álvaro Coelho Jesus                                                |
| Atores         | Mercado.                                                           |
| Sumário        | Mercado registra os produtos do pedido.                            |
| Pré-Requisitos | Pedido ter sido aceito pelo mercado.                               |
| Pós Condições  | Sistema registra que o pedido está com status de saiu para entrega.|

## Fluxo Principal

```
1. O Mercado solicita lista de pedidos confirmados e que estão com o status como `em separação`.
2. Sistema exibe lista de pedidos confirmados.
3. Mercado seleciona um pedido.
4. Mercado registra os produtos que estão sendo separados.
5. Mercado confirma que finalizou a separação e a confirmação dos produtos.
6. Sistema registra que os produtos foram confirmados e atualiza o status do pedido para `Pedido enviado para entrega`
```

### Fluxo Alternativo

```
4b. O Mercado solicita negociação com o comprador.
4b1. O Sistema solicita mensagem do Mercado a enviar ao comprador.
4b2. O Mercado descreve sua negociação.
4b3. O Sistema notifica o Mercado que a solicitação de negociação foi enviada.
4b4. Retorna ao passo 4 do Fluxo Principal.
```

## Fluxo exceção

```

```
