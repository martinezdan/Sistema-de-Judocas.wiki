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
1.     Executar o teste com dados válidos:
1.         Inserir os dados do aluno.
1.         Clicar em "Confirmar cadastro".
1.     Verificar se o sistema confirma a filiação e fornece o número de filiado.

Cenário 02

    Assegurar que o aluno não esteja cadastrado.
    Executar o teste com dados inválidos:
        Inserir dados inválidos.
        Clicar em "Confirmar cadastro".
    Verificar se o sistema exibe uma mensagem de erro solicitando dados válidos.

Cenário 03

    Assegurar que o aluno não esteja cadastrado.
    Executar o teste com dados incompletos:
        Inserir dados, omitindo campos obrigatórios.
        Clicar em "Confirmar cadastro".
    Verificar se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.


