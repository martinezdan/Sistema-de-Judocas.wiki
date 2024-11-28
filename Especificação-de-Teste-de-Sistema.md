# Especificação de Teste de Sistema

## CSU | E1 - Adicionar Aluno

### Tabela de Cenário

| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| Cenário 01  | Fluxo Principal                    |
| Cenário 02  | Fluxo Principal + Fluxo Alternativo 6.a |
| Cenário 03  | Fluxo Principal + Fluxo Alternativo 6.b |

### Tabela de Decisão

| Tabela de Decisão | Cenário 01             | Cenário 02                                | Cenário 03                                     |
|--------------------|------------------------|-------------------------------------------|-----------------------------------------------|
| **Dados do Aluno** | Válidos               | Inválidos                                 | Faltando                                      |
| **Pós-condição**   | Cadastrado            | Erro: dados inválidos, solicita correção  | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

### Roteiro de Teste

**Cenário 01**

1. Assegurar que o aluno não esteja cadastrado.
2. Executar o teste com dados válidos:
   - Inserir os dados do aluno.
   - Clicar em "Confirmar cadastro".
3. Verificar se o sistema confirma a filiação e fornece o número de filiado.

**Cenário 02**

1. Assegurar que o aluno não esteja cadastrado.
2. Executar o teste com dados inválidos:
   - Inserir dados inválidos.
   - Clicar em "Confirmar cadastro".
3. Verificar se o sistema exibe uma mensagem de erro solicitando dados válidos.

**Cenário 03**

1. Assegurar que o aluno não esteja cadastrado.
2. Executar o teste com dados incompletos:
   - Inserir dados, omitindo campos obrigatórios.
   - Clicar em "Confirmar cadastro".
3. Verificar se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E2 - Buscar Aluno

### Tabela de Cenário

| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| Cenário 01  | Fluxo Principal                    |
| Cenário 02  | Fluxo Principal + Fluxo Alternativo 4.a |

### Tabela de Decisão

| Tabela de Decisão | Cenário 01             | Cenário 02                                     |
|--------------------|------------------------|-----------------------------------------------|
| **Dados do Aluno** | Encontrado            | Não encontrado                                |
| **Pós-condição**   | Exibe dados do aluno  | Erro: aluno não encontrado, solicita nova pesquisa |

### Roteiro de Teste

**Cenário 01**

1. Assegurar que o aluno está cadastrado.
2. Executar o teste de busca com dados válidos:
   - Inserir dados do aluno.
   - Clicar em "Buscar".
3. Verificar se o sistema exibe a lista de possíveis alunos.

**Cenário 02**

1. Buscar um aluno inexistente.
2. Executar o teste de busca:
   - Inserir dados de um aluno não cadastrado.
   - Clicar em "Buscar".
3. Verificar se o sistema informa que o aluno não foi encontrado.

---

## CSU | E3 – Atualizar Aluno

### Tabela de Cenário

| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| Cenário 01  | Fluxo Principal                    |
| Cenário 02  | Fluxo Principal + Fluxo Alternativo 3.a |
| Cenário 03  | Fluxo Principal + Fluxo Alternativo 6.a |
| Cenário 04  | Fluxo Principal + Fluxo Alternativo 6.b |

### Tabela de Decisão

| Tabela de Decisão | Cenário 01             | Cenário 02                   | Cenário 03                                | Cenário 04                                     |
|--------------------|------------------------|-------------------------------|-------------------------------------------|-----------------------------------------------|
| **Dados do Aluno** | Localizado e válidos  | Não localizado               | Inválidos                                 | Faltando                                      |
| **Pós-condição**   | Atualização confirmada| Procura Aluno com outros dados| Erro: dados inválidos, solicita correção  | Erro: faltando dados, solicita preenchimento obrigatório |

### Roteiro de Teste

**Cenário 01**

1. Assegurar que o aluno está cadastrado.
2. Executar o teste de atualização:
   - Inserir número de registro do aluno.
   - Inserir novos dados válidos.
   - Clicar em "Atualizar Dados".
3. Verificar se o sistema confirma a atualização.

**Cenário 02**

1. Assegurar que o aluno está cadastrado.
2. Executar o teste de consulta:
   - Clicar em "Procurar Aluno".
   - Inserir informações conhecidas sobre o aluno.
   - Clicar em "Buscar".
3. Verificar se o sistema retorna uma lista com os possíveis alunos.

**Cenário 03**

1. Assegurar que o aluno está cadastrado.
2. Executar o teste de atualização:
   - Inserir número de registro do aluno.
   - Inserir dados inválidos.
   - Clicar em "Atualizar Dados".
3. Verificar se o sistema exibe uma mensagem de erro solicitando correção dos dados.

**Cenário 04**

1. Assegurar que o aluno está cadastrado.
2. Executar o teste de atualização:
   - Inserir número de registro do aluno.
   - Omitir dados obrigatórios.
   - Clicar em "Atualizar Dados".
3. Verificar se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

## CSU | E4 - Adicionar Professor

### Tabela de Cenário

| Cenários    | Sequência                           |
|-------------|-------------------------------------|
| Cenário 01  | Fluxo Principal                    |
| Cenário 02  | Fluxo Principal + Fluxo Alternativo 4.4.a |
| Cenário 03  | Fluxo Principal + Fluxo Alternativo 7.a |
| Cenário 04  | Fluxo Principal + Fluxo Alternativo 7.b |

### Tabela de Decisão

| Tabela de Decisão | Cenário 01             | Cenário 02                     | Cenário 03                                | Cenário 04                                     |
|--------------------|------------------------|---------------------------------|-------------------------------------------|-----------------------------------------------|
| **Dados do Professor** | Encontrado e válidos  | Não encontrado               | Inválidos                                 | Faltando                                      |
| **Pós-condição**   | Professor cadastrado   | Erro: professor não encontrado| Erro: dados inválidos, solicita correção  | Erro: faltando dados, solicita preenchimento dos campos obrigatórios |

### Roteiro de Teste

**Cenário 01**

1. Assegurar que o professor não esteja cadastrado.
2. Executar o teste com dados válidos:
   - Inserir os dados do professor.
   - Clicar em "Confirmar cadastro".
3. Verificar se o sistema confirma o cadastro do professor.

**Cenário 02**

1. Buscar um professor inexistente.
2. Executar o teste de busca:
   - Inserir dados de um professor não cadastrado.
   - Clicar em "Buscar".
3. Verificar se o sistema informa que o professor não foi encontrado.

**Cenário 03**

1. Assegurar que o professor está cadastrado.
2. Executar o teste de atualização:
   - Inserir número de registro do professor.
   - Inserir dados inválidos.
   - Clicar em "Atualizar Dados".
3. Verificar se o sistema exibe uma mensagem de erro solicitando correção dos dados.

**Cenário 04**

1. Assegurar que o professor está cadastrado.
2. Executar o teste de atualização:
   - Inserir número de registro do professor.
   - Omitir dados obrigatórios.
   - Clicar em "Atualizar Dados".
3. Verificar se o sistema exibe uma mensagem de erro solicitando preenchimento dos dados obrigatórios.

---

Continua em outro comentário devido ao limite de caracteres. **Parte 2 em breve!**
