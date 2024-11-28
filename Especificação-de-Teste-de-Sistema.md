## CSU | E1 - Adicionar Aluno
### Tabela de Cenário
| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| **Cenário 01** | Fluxo Principal                   |
| **Cenário 02** | Fluxo Principal + Fluxo Alternativo 6.a |
| **Cenário 03** | Fluxo Principal + Fluxo Alternativo 6.b |

### Tabela de Decisão
| Tabela de Decisão | Cenário 01             | Cenário 02                                | Cenário 03                                     |
|--------------------|------------------------|-------------------------------------------|-----------------------------------------------|
| **Dados do Aluno** | Válidos               | Inválidos                                 | Faltando                                      |
| **Pós-condição**   | Cadastrado            | Erro: dados inválidos, solicita correção  | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

