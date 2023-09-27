|                   | CSU001 - Realiza Cadastro                                                     |
| ----------------- | ----------------------------------------------------------------------------- |
| Atores            | Comprador/Mercado                                                             |
| Sumário           | Realizar cadastro no sistema                                                  |
| Pré-Requisitos    | Iwaste exibe a página de cadastro requisitando os dados dos usuários          |
| Pós-Condições     | Iwaste irá armazenar os dados dos usuários e realizar a autenticação de ambos |
| Ponto de Inclusão | Não existe ponto de inclusão                                                  |
| Ponto de Extensão | Não existe ponto de extensão                                                  |

## Fluxo Principal:
```
1. O cliente acessa o sistema.
2. Iwaste exibe a página de cadastro.
3. O cliente preenche as informações requisitadas
4. Iwaste valida os dados recebidos do cliente
5. Iwaste armazena os dados do cliente
6. Iwaste libera o acesso do cliente ao sistema
7. Cliente tem acesso liberado ao sistema
```

## Fluxo alternativo:
```
1. O cliente preencheu os dados incorretamente
2. Iwaste informa cliente que os dados estão errados
3. Iwaste retorna o cliente para o passo 3 do fluxo principal
```

## Fluxo incorreto:
```
1. O cliente não preencheu todos os dados obrigatórios
2. Iwaste avisa o cliente que necessita preencher todos os dados obrigatórios
3. Iwaste retorna o cliente para o passo 3 do fluxo principal
```