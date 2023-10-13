|                | CSU003 - Disponibilizar Catálogo dos Produtos       |
| -------------- | --------------------------------------------------- |
| Feito por      | Álvaro Coelho Jesus                                 |
| Atores         | Mercado.                                            |
| Sumário        | Mercado informa quais produtos estarão disponíveis. |
| Pré-Requisitos | Não existe Pré-Requisitos.                          |
| Pós Condições  | Sistema registra os produtos do mercado             |

## Fluxo Principal:

```
1. Mercado solicita adição de um produto.
2. O sistema exibe as informações necessárias para adicionar um produto.
3. O mercado preenche os dados solicitados.
4. O sistema exibe as informações preenchidas para confirmação do mercado.
5. Mercado confirma as informações.
6. Sistema registra os dados do produto.
```

### Fluxo Alternativo:

```

```

## Fluxo exceção:

```
5b. O mercado não envia seu catálogo de produtos.
5b1. Retorna ao passo 3. do fluxo principal.
```
