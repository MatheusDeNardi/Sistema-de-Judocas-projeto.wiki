
| Caso de Uso    | **E1 - Adicionar Aluno**                                                       |
|----------------|--------------------------------------------------------------------------------|
| Descrição      | Registra dados do aluno no sistema                                             |
|----------------|--------------------------------------------------------------------------------|
| Ator(es)       | Primário: Secretário                                                           |
|                | Secundário: Aluno, Professor                                                   |
|----------------|--------------------------------------------------------------------------------|
| Prioridade     | Alta                                                                           |
|----------------|--------------------------------------------------------------------------------|
| Risco          | Baixo                                                                          |
|----------------|--------------------------------------------------------------------------------|
| Pré-condições/ | 1. O secretário está com o sistema iniciado na tela principal.                 |
| Suposições     | 2. A taxa de filiação já foi paga.                                             |
|----------------|--------------------------------------------------------------------------------|
| Trigger        | O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;    |
|----------------|--------------------------------------------------------------------------------|
| Fluxo de       | 1. O Aluno ou Professor solicita filiação de um aluno;                         |
| Eventos        | 2. O Secretário seleciona a opção "Cadastrar Aluno" do sistema;                |
|                | 3. O Sistema exibe a tela de cadastro de alunos;                               |
|                | 4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado;            |
|                | 5. O Secretário insere os dados do Aluno no sistema;                           |
|                | 6. O Secretário seleciona a opção “Confirmar Cadastro”;                        |
|                |7. O Sistema confirma a filiação do Aluno e fornece o número de filiado;        |
|----------------|--------------------------------------------------------------------------------|
| Fluxo          | 6.a Dados inválidos foram fornecidos                                           |
| Alternativo    | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os |
|                | mesmos sejam corrigidos;                                                       |
|                | 6.a.2 Retorna para o passo 3.                                                  |
|                | 6.b Dados obrigatórios não foram fornecidos                                    |
|                | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita |
|                | que os mesmos sejam fornecidos;                                                |
|                | 6.b.2 Retorna para o passo 3.                                                  |
|----------------|--------------------------------------------------------------------------------|
| Pós-condições  | 1. O sistema emitir carteira de filiado.                                       |
|----------------|--------------------------------------------------------------------------------|
| Requisitos     | E1-1. Usabilidade                                                              |
| não-funcionais | E1-2. Confiabilidade                                                           |
| relacionados   |                                                                                |
|----------------|--------------------------------------------------------------------------------|









| Caso de Uso    | **E2 - Buscar Aluno**                                                          |
|----------------|--------------------------------------------------------------------------------|
| Descrição      | Pesquisa por alunos cadastrados no sistema                                     |
|----------------|--------------------------------------------------------------------------------|
| Ator(es)       | Primário: Secretário                                                           |
|----------------|--------------------------------------------------------------------------------|
| Prioridade     | Alta                                                                           |
|----------------|--------------------------------------------------------------------------------|
| Risco          | Baixo                                                                          |
|----------------|--------------------------------------------------------------------------------|
| Pré-condições/ | 1. Já existem alunos cadastrados no sistema;                                   |
| Suposições     | 2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;       |
|                | 3. O secretário está com o sistema iniciado na tela principal.                 |
|----------------|--------------------------------------------------------------------------------|
| Trigger        | O Secretário necessita dos dados de um aluno; Atualização de aluno;            |
|----------------|--------------------------------------------------------------------------------|
| Fluxo de       | 1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;                |
| Eventos        | 2. O Sistema exibe a tela de busca de alunos;                                  |
|                | 3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;     |
|                | 4. O Secretário seleciona a opção “Buscar”;                                    |
|                | 5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma    |
|                | lista de possíveis alunos que o Secretário estava procurando.                  |
|----------------|--------------------------------------------------------------------------------|
| Fluxo          | 4.a O Sistema não encontrou nenhum Aluno com os dados informados.              |
| Alternativo    | 4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos|
|                | 4.a.2 Retorna para o passo 2.                                                  |
|----------------|--------------------------------------------------------------------------------|
| Pós-condições  |                                                                                |
|----------------|--------------------------------------------------------------------------------|
| Requisitos     | E1-1. Performance                                                              |
| não-funcionais |                                                                                |
| relacionados   |                                                                                |
|----------------|--------------------------------------------------------------------------------|








| Caso de Uso    | **E3 - Atualizar Aluno**                                                       |
|----------------|--------------------------------------------------------------------------------|
| Descrição      | Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.      |
|----------------|--------------------------------------------------------------------------------|
| Ator(es)       | Primário: Secretário                                                           |
|                | Secundário: Aluno, Professor                                                   |
|----------------|--------------------------------------------------------------------------------|
| Prioridade     | Alta                                                                           |
|----------------|--------------------------------------------------------------------------------|
| Risco          | Baixo                                                                          |
|----------------|--------------------------------------------------------------------------------|
| Pré-condições/ | 1. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras|
| Suposições     | informações para que possa localizá-lo no sistema;                             |
|                | 2. O secretário está com o sistema iniciado na tela principal.                 |
|----------------|--------------------------------------------------------------------------------|
| Trigger        | Mudanças nos dados pessoais do Aluno são notificados ao Secretário             |
|                | por Professor ou Aluno.                                                        |
|----------------|--------------------------------------------------------------------------------|
| Fluxo de       | 1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;                |
| Eventos        | 2. O Sistema exibe a tela de atualização dos alunos;                           |
|                | 3. O Secretário fornece ao sistema o número de registro do Aluno a ser         |
|                | atualizado;                                                                    |
|                | 4. O Sistema exibe os dados do Aluno a ser atualizado;                         |
|                | 5. O Secretário fornece os novos dados do Aluno;                               |
|                | 6. O Secretário seleciona a opção “Atualizar Dados”                            |
|                | 7. O Sistema confirma a atualização dos dados do Aluno;                        |
|----------------|--------------------------------------------------------------------------------|
| Fluxo          | 3.a. O Secretário não sabe o número de registro do Aluno                       |
| Alternativo    | 3.a.1 O Secretário seleciona a opção “Procurar Aluno”                          |
|                | 3.a.2 O Sistema mostra a tela de busca de alunos;                              |
|                | 3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;  |
|                | 3.a.4 O Secretário seleciona a opção “Buscar”;                                 |
|                | 3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma |
|                | lista de possíveis alunos que o Secretário estava procurando.                  |
|                | 3.a.6 O Secretário seleciona o Aluno que está procurando.                      |
|                | 6.a Dados inválidos foram fornecidos.                                          |
|                | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os |
|                | mesmos sejam corrigidos;                                                       |
|                | 6.a.2 Retorna para o passo 3.                                                  |
|                | 6.b Dados obrigatórios não foram fornecidos                                    |
|                | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita |
|                | que os mesmos sejam fornecidos;                                                |
|                | 6.b.2 Retorna para o passo 3.                                                  |
|----------------|--------------------------------------------------------------------------------|
| Pós-condições  |                                                                                |
|----------------|--------------------------------------------------------------------------------|
| Requisitos     | E1-1. Usabilidade                                                              |
| não-funcionais | E1-2. Confiabilidade                                                           |
| relacionados   |                                                                                |
|----------------|--------------------------------------------------------------------------------|








