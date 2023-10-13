|                   | CSU004 - Disponibilizar Catálogo dos Produtos                                 |
| ----------------- | ----------------------------------------------------------------------------- |
| Feito por         | Álvaro Coelho Jesus                                                           |
| Atores            | Mercado.                                                                      |
| Sumário           | Mercado informa quais produtos estarão disponíveis.                           |
| Pré-Requisitos    | Não existe Pré-Requisitos.                                                    |
| Pós Condições     | Não existe Pós Condições.                                                     |
| Ponto de Inclusão | Não existe ponto de inclusão.                                                 |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. O sistema solicita informações dos produtos do mercado.
2. O mercado envia seu catálogo de produtos.
3. O sistema salva catálogo do mercado para exibir para futuros compradores.
```

## Fluxo exceção:
```
2b. O mercado não envia seu catálogo de produtos.
2b1. Retorna ao passo 1. do fluxo principal.
```