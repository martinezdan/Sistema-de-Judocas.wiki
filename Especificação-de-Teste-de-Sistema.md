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

### Roteiro de Teste

Cenário 01

 1. Assegurar que o aluno não esteja cadastrado.
1.  Executar o teste com dados válidos:
  1.  Inserir os dados do aluno.
  1.  Clicar em "Confirmar cadastro".
1.  Verificar se o sistema confirma a filiação e fornece o número de filiado.

Cenário 02

1. Assegurar que o aluno não esteja cadastrado.
1. Executar o teste com dados inválidos:
1. Inserir dados inválidos.
1. Clicar em "Confirmar cadastro".
1. Verificar se o sistema exibe uma mensagem de erro solicitando dados válidos.

Cenário 03

1. Assegurar que o aluno não esteja cadastrado.
1. Executar o teste com dados incompletos:
1. Inserir dados, omitindo campos obrigatórios.
1. Clicar em "Confirmar cadastro".
1. Verificar se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

## CSU | E2 - Buscar Aluno
### Tabela de Cenário
| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| **Cenário 01** | Fluxo Principal                   |
| **Cenário 02** | Fluxo Principal + Fluxo Alternativo 4.a |

### Tabela de Decisão
| Tabela de Decisão | Cenário 01             | Cenário 02                                     |
|--------------------|------------------------|-----------------------------------------------|
| **Dados do Aluno** | Encontrado            | Não encontrado                                |
| **Pós-condição**   | Exibe dados do aluno  | Erro: aluno não encontrado, solicita nova pesquisa |

### Roteiro de Teste

Cenário 01

 
1. Assegurar que o aluno está cadastrado.
1. Executar o teste de busca com dados válidos:
1. Inserir dados do aluno.
1. Clicar em "Buscar".
1. Verificar se o sistema exibe a lista de possíveis alunos.

Cenário 02

1. Buscar um aluno inexistente.
1. Executar o teste de busca:
1. Inserir dados de um aluno não cadastrado.
1. Clicar em "Buscar".
1. Verificar se o sistema informa que o aluno não foi encontrado.






