|                | CSU003 - Disponibilizar Catálogo dos Produtos       |
| -------------- | --------------------------------------------------- |
| Feito por      | Álvaro Coelho Jesus                                 |
| Atores         | Mercado.                                            |
| Sumário        | Mercado informa quais produtos estarão disponíveis. |
| Pré-Requisitos | Não existe Pré-Requisitos.                          |
| Pós Condições  | Sistema registra os produtos do mercado.            |

## Fluxo Principal:

```
1. Mercado solicita adição de um produto.
2. O Sistema solicita informações necessárias para adicionar um produto.
3. O Mercado informa os dados solicitados.
4. O Sistema exibe as informações preenchidas para confirmação do mercado.
5. O Mercado confirma as informações.
6. O Sistema notifica o mercado que o produto foi incrementado ao catálogo.
```

### Fluxo Alternativo:

```

```

## Fluxo exceção:

```
5b. O mercado não confirma as informações do produto.
5b1. Retorna ao passo 2. do fluxo principal.
```
