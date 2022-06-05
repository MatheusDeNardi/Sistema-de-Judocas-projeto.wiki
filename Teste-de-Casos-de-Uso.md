# Adicionar Aluno

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                      |
| --------- | --------------- | -------------------- |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6A |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6B |
### Tabela de Decisão
| ID Cenário:      | 1                                                                       | 2                                                                                                    | 3                                                                                                           |
| ---------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Nome             | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Registro CBJ     | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| CPF              | Ok                                                                      | Invalido                                                                                             | Não Preenchido                                                                                              |
| E-mail           | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Data Nascimento  | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| RG               | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Orgão Expedidor  | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Fone 1           | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Fone 2           | Ok                                                                      | Ok                                                                                                   | Ok                                                                                                          |
| Cadastrar        | Pressionado                                                             | Pressionado                                                                                          | Pressionado                                                                                                 |
| Pós Condição     | O Sistema confirma a filiação do Aluno<br>e fornece o número de filiado | O Sistema informa que dados inválidos foram fornecidos e<br>solicita que os mesmos sejam corrijidos; | O Sistema informa que dados obrigatórios não foram<br>fornecidos e solicita que os mesmos sejam fornecidos; |
| Resultado Obtido | "Aluno cadastrado com Sucesso"                                          | "Aluno cadastrado com Sucesso"                                                                       | "Aluno cadastrado com Sucesso"                                                                              |
### Roteiro de Testes
| Coluna 1 |                                                                     |
| -------- | ------------------------------------------------------------------- |
| a.       | Seleciona a opção “Cadastrar Aluno”                                 |
| b.       | Inserir dados validos em todos os campos                            |
| c.       | Clicar no botão Cadastrar                                           |
| d.       | Verificar a filiação do Aluno e o fornecimento do número de filiado |

| Coluna 2 |                                                                                                                  |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Cadastrar Aluno”                                                                              |
| b.       | Inserir dados invalido em alguns os campos                                                                       |
| c.       | Clicar no botão Cadastrar                                                                                        |
| d.       | Verificar se o sistema informa que dados inválidos foram fornecidos e<br>solicita que os mesmos sejam corrijidos |

| Coluna 3 |                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Cadastrar Aluno”                                                                                     |
| b.       | Não preencher dados obrigatórios                                                                                        |
| c.       | Clicar no botão Cadastrar                                                                                               |
| d.       | Verificar se o sistema informa que dados obrigatórios não foram<br>fornecidos e solicita que os mesmos sejam fornecidos |
# Buscar Aluno

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                      |
| --------- | --------------- | -------------------- |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4A |
### Tabela de Decisão
| ID Cenário:        | 1                                                                                     | 2                                                               |
| ------------------ | ------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Registro FPIJ      | Válido                                                                                | Invalido                                                        |
| Nome               | Válido                                                                                | Invalido                                                        |
| Buscar             | Pressionado                                                                           | Pressionado                                                     |
| Pós Condição       | o sistema retorna uma lista de possíveis alunos<br>que o Secretário estava procurando | O Sistema não encontrou nenhum Aluno<br>com os dados informados |
| Resultados Obtidos | Alunos procurados encotrados.                                                         | Nenhum resultado.                                               |
### Roteiro de Testes
| Coluna 1 |                                                                                                    |
| -------- | -------------------------------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Buscar Aluno”                                                                   |
| b.       | Preencher os dados                                                                                 |
| c.       | Clicar no botão Buscar                                                                             |
| d.       | Verificar se o sistema retorna uma lista de possíveis alunos<br>que o Secretário estava procurando |

| Coluna 2 |                                                                               |
| -------- | ----------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Buscar Aluno”                                              |
| b.       | Preencher os dados incorretamente                                             |
| c.       | Clicar no botão Buscar                                                        |
| d.       | Verificar se o sistema não encontrou nenhum Aluno<br>com os dados informados  |

| Pré-Condições do Roteiro                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Aluno cadastrado**:<br>Nome: Paulo Sérgio<br>Registro Cbj: 1010<br>CPF: 333.444.558-01<br>E-mail: ps@gmail.com<br>DataNasc: 17 de maio de 1921<br>RG: 52.181.732-7<br>Órgão Expedidor: SSP<br>Fone 1: 979590-921<br>Fone 2: 929390-922 |
# Atualizar Aluno

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                      |
| --------- | --------------- | -------------------- |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3A |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6A |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6B |
### Tabela de Decisão
| ID Cenário:        | 1                                                   | 2                                                   | 3                                                                                                      | 4                                                                                                             |
| ------------------ | --------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Registro FPIJ      | Válido                                              | Invalido                                            | Válido                                                                                                 | Válido                                                                                                        |
| Nome               | Válido                                              | Válido                                              | Invalido                                                                                               | Invalido                                                                                                      |
| Buscar             | Pressionado                                         | Pressionado                                         | Pressionado                                                                                            | Pressionado                                                                                                   |
| Pós Condição       | O Sistema confirma a atualização dos dados do Aluno | O Sistema confirma a atualização dos dados do Aluno | O Sistema informa que dados inválidos foram<br>fornecidos e solicita que os mesmos sejam<br>corrijidos | O Sistema informa que dados obrigatórios<br>não foram fornecidos e solicita que os<br>mesmos sejam fornecidos |
| Resultados Obtidos | "Aluno alterado com sucesso."                       | "Aluno alterado com sucesso."                       | "Aluno alterado com sucesso."                                                                          | Cadastro limpo e depois fechado                                                                               |
### Roteiro de Testes
| Coluna 1 |                                                                  |
| -------- | ---------------------------------------------------------------- |
| a.       | Seleciona a opção “Atualizar Aluno”                              |
| b.       | Preencher os dados corretamente                                  |
| c.       | Clicar no botão Buscar                                           |
| d.       | Selecionar o aluno                                               |
| e.       | Atualizar os dados do aluno                                      |
| f.       | Verificar se o sistema confirma a atualização dos dados do Aluno |

| Coluna 2 |                                                                  |
| -------- | ---------------------------------------------------------------- |
| a.       | Seleciona a opção “Atualizar Aluno”                              |
| b.       | Preencher somente o nome                                         |
| c.       | Clicar no botão Buscar                                           |
| d.       | Selecionar o aluno                                               |
| e.       | Atualizar os dados do aluno                                      |
| f.       | Verificar se o sistema confirma a atualização dos dados do Aluno |

| Coluna 3 |                                                                                                                     |
| -------- | ------------------------------------------------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Atualizar Aluno”                                                                                 |
| b.       | Preencher com dados inválidos                                                                                       |
| c.       | Clicar no botão Buscar                                                                                              |
| d.       | Verificar se o sistema informa que dados inválidos foram<br>fornecidos e solicita que os mesmos sejam<br>corrijidos |

| Pré-Condições do Roteiro                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Aluno cadastrado**:<br>Nome: Paulo Sérgio<br>Registro Cbj: 1010<br>CPF: 333.444.558-01<br>E-mail: ps@gmail.com<br>DataNasc: 17 de maio de 1921<br>RG: 52.181.732-7<br>Órgão Expedidor: SSP<br>Fone 1: 979590-921<br>Fone 2: 929390-922 |
# Adicionar Professor

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                        |
| --------- | --------------- | ---------------------- |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.4A |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 7A   |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 7B   |
### Tabela de Decisão


| **Pré-Condições do Roteiro**                                                                                |
| ------------------------------------------------------------------------------------------------------- |
| Entidade cadastrado:<br>Nome: IEF<br>CNPJ: 03.777.708/0001-80<br>Tel 1: 2448-8865<br>Tel 2: 2342-0865 |