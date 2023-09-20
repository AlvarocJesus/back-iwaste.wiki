## Atores

Ator | Descrição
--------- | ------
Comprador | Usuário final que realizará suas compras
Mercado | Usuário que irá disponibilizar seus produtos para a venda
Gateway de Pagamento | Sistema externo que gerenciará o pagamento

## Casos de uso

Caso | Ator | Descrição
--------- | ------ | ------
Cadastro | Comprador e Mercado | Funcionalidade em que o Comprador e o Mercado irão requisitar a entrada no sistema |
Pedido de compra | Comprador | Funcionalidade em que o comprador seleciona o mercado que deseja realizar suas compras e os produtos |
Acompanhar pedido | Comprador | Funcionalidade para conseguir monitorar o andamento de seu pedido |
Efetuar pagamento | Comprador | Funcionalidade em que o comprador para pelo seu pedido |
Confirmar pedido | Mercado | Funcionalidade em que o mercado aceita o pedido do comprador |
Recusar pedido | Mercado | Funcionalidade em que o mercado aceita o recusa do comprador |
Enviar para entrega | Mercado | Funcionalidade em que o mercado envia os produtos do pedido para a entrega |
Separa pedido | Mercado | Funcionalidade em que o mercado mostra para o comprador que está fazendo a separação de seu pedido |
Cadastrar produtos | Mercado | Funcionalidade em que o mercado adiciona seus produtos para a venda |
Gerencia pagamento | Gateway de pagamento | Funcionalidade em que se externalizará o gerenciamento do pagamento de acordo com a forma de pagamento do comprador |
