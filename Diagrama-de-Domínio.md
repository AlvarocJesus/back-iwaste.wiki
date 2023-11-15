![Diagrama de Domínio](https://github.com/AlvarocJesus/back-iwaste/blob/master/.github/assets/diagrama_classe.drawio.png)



## Dicionário de Domínio

## Cliente

| Atributos               | Descrição                                                 |
| ----------------------- | --------------------------------------------------------- |
| Nome                    | Nome do cliente que participará do processo de compra.    |
| Localização             | Localização fornecida pelo cliente.                       |

## Mercado

| Atributos               | Descrição                                                         |
| ----------------------- | ----------------------------------------------------------------- |
| Nome                    | Nome do Mercado que disponibilizará seus produtos para compra.    |
| Localização             | Localização do Mercado de onde será enviado os produtos.          |

## Produto

| Atributos               | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| Nome                    | Nome do Produto disponível.                                |
| Marca                   | Marca do Produto disponível.                               |
| Quantidade              | Quantidade disponível do mesmo Produto.                    |
| Preço                   | Preço da unidade do Produto.                               |
| Data de Validade        | Data de validade do lote do produto.                       |

## Pagamento

| Atributos               | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| Nota Fiscal             | Nota fiscal emitida referente ao Pagamento do Pedido.      |
| Nome do Cliente         | Nome do Cliente correspondente ao Pedido e Pagamento.      |
| Número do Pedido        | Número do Pedido correspondente ao Cliente.                |

## Catálogo de Produtos

| Atributos               | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| Nome do Mercado         | Nome do Mercado referente ao Catálogo de Produtos.         |
| Produtos                | Produtos que compõe o Catálogo do Mercado.                 |

## Pedido

| Atributos               | Descrição                                                  |
| ----------------------- | ---------------------------------------------------------- |
| Número do Pedido        | Número de identificação do Pedido emitido pelo Sistema.    |
| Produtos                | Lista de Produtos que compõe o Pedido.                     |
| Valor Total             | Valor Total da compra do Pedido.                           |
| Localização de Entrega  | Localização de Entrega do Pedido fornecida pelo Cliente.   |
| Nome do Cliente         | Nome do Cliente que realizou o Pedido.                     |

