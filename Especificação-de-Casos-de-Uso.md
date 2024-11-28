| Campo                           | Descrição                                                                                     |
|---------------------------------|-----------------------------------------------------------------------------------------------|
| **Caso de Uso**                 | E1 - Adicionar Aluno                                                                          |
| **Descrição**                   | Registra dados do aluno no sistema                                                            |
| **Atores**                      | Primário: Secretário<br>Secundário: Aluno, Professor                                          |
| **Prioridade**                  | Alta                                                                                         |
| **Risco**                       | Baixo                                                                                        |
| **Pre-condições**               | 1. O secretário está com o sistema iniciado na tela principal.<br>2. A taxa de filiação já foi paga. |
| **Trigger**                     | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação                   |
| **Fluxo de Eventos**            | 1. O Aluno ou Professor solicita filiação de um aluno.<br>2. O Secretário seleciona a opção “Cadastrar Aluno” no sistema.<br>3. O Sistema exibe a tela de cadastro de alunos.<br>4. O Aluno ou Professor fornece os dados do aluno.<br>5. O Secretário insere os dados no sistema.<br>6. O Secretário seleciona a opção “Confirmar Cadastro”.<br>7. O Sistema confirma a filiação e fornece o número de filiado. |
| **Fluxo Alternativo**           | 6.a Dados inválidos foram fornecidos<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios não foram fornecidos<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que sejam preenchidos;<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**               | 1. O Sistema emitir carteira de filiado                                                      |
| **Requisitos não-funcionais**   | E1-1. Usabilidade<br>E1-2. Confiabilidade                                                    |
