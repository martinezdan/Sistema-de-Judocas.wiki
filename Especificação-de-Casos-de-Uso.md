<html><body>
<!--StartFragment-->
Caso de Uso | E1 - Adicionar Aluno
-- | --
Descrição | Registra dados do aluno no sistema
Atores | Primário: Secretário Secundário: Aluno, Professor
Prioridade | Alta
Risco | Baixo
Pre-condições | 1. O secretário está com o sistema iniciado na tela principal.  2. A taxa de filiação já foi paga.
Trigger | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação
Fluxo de Eventos | 1. O Aluno ou Professor solicita filiação de um aluno.  2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema.  3. O Sistema exibe a tela de cadastro de alunos.  4. O Aluno ou Professor fornece os dados do aluno.  5. O Secretário insere os dados no sistema.  6. O Secretário seleciona a opção “Confirmar Cadastro”.  7. O Sistema confirma a filiação e fornece o número de filiado.
Fluxo Alternativo | 6.a Dados inválidos foram fornecidos  6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;  6.a.2 Retorna para o passo 3.  6.b Dados obrigatórios não foram fornecidos  6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;  6.b.2 Retorna para o passo 3.6.a Dados inválidos foram fornecidos  6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;  6.a.2 Retorna para o passo 3.  6.b Dados obrigatórios não foram fornecidos  6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;  6.b.2 Retorna para o passo 3.
Pós-condições | 1. O Sistema emitir carteira de filiado
Requisitos não-funcionais relacionados | E1-1. Usabilidade  E1-2. Confiabilidade

<!--EndFragment-->
</body>
</html>