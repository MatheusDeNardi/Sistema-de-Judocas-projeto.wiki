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

| Coluna 4 |                                                                                                                            |
| -------- | -------------------------------------------------------------------------------------------------------------------------- |
| a.       | Seleciona a opção “Atualizar Aluno”                                                                                        |
| b.       | Não preencher dados obrigatórios                                                                                           |
| c.       | Clicar no botão Buscar                                                                                                     |
| d.       | Verificar se o sistema informa que dados obrigatórios<br>não foram fornecidos e solicita que os<br>mesmos sejam fornecidos |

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
| Id cenário            | 1                                              | 2                               | 3                                                                                                 | 4                                                                                                       |
| --------------------- | ---------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Nome                  | Ok                                             | Ok                              | Ok                                                                                                | Inválido                                                                                                |
| Registro Cbj          | Ok                                             | Ok                              | Ok                                                                                                | Inválido                                                                                                |
| CPF                   | Ok                                             |                                 | Ok                                                                                                | Inválido                                                                                                |
| E-mail                | Ok                                             | Ok                              | Ok                                                                                                | Ok                                                                                                      |
| Data de Nascimento    | Ok                                             | Ok                              | Ok                                                                                                | Ok                                                                                                      |
| RG                    | Ok                                             |                                 | Inválido                                                                                          | Ok                                                                                                      |
| Órgão Expedidor       | Ok                                             |                                 | Ok                                                                                                | Ok                                                                                                      |
| Fone 1                | Ok                                             |                                 | Ok                                                                                                | Ok                                                                                                      |
| Fone 2                | Ok                                             |                                 | Ok                                                                                                | Ok                                                                                                      |
| Entidades             | Ok                                             | Ok                              | Ok                                                                                                | Ok                                                                                                      |
| Botão Cadastrar       | Pressionado                                    |                                 | Pressionado                                                                                       | Pressionado                                                                                             |
| Botão Cancelar        |                                                |                                 | \-                                                                                                | \-                                                                                                      |
| Pós Condição Esperada | O sistema emite a carteira de filiado          | O sistema mostra os professores | O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
| Resultado Observado   | Mensagem "Professor cadastrado com<br>sucesso" | O sistema mostra os professores | Mensagem "Professor cadastrado com sucesso"                                                       | Mensagem "Professor cadastrado com<br>sucesso"                                                          |

| **Pré-Condições do Roteiro**                                                                                |
| ------------------------------------------------------------------------------------------------------- |
| Entidade cadastrado:<br>Nome: IEF<br>CNPJ: 03.777.708/0001-80<br>Tel 1: 2448-8865<br>Tel 2: 2342-0865 |
### Roteiro de Testes
| Coluna 1 |                                                    |
| -------- | -------------------------------------------------- |
| a.       | Seleciona a opção “Adicionar Professor”            |
| b.       | Preencher dados corretamentes                      |
| c.       | Clicar no botão cadastrar                          |
| d.       | Verificar se o sistema emite a carteira de filiado |

| Coluna 2 |                                                    |
| -------- | -------------------------------------------------- |
| a.       | Seleciona a opção “Adicionar Professor”            |
| b.       | Preencher dados corretamentes                      |
| c.       | Clicar no botão buscar                             |
| d.       | Verificar se o sistema mostra os professores       |

| Coluna 3 |                                                    |
| -------- | -------------------------------------------------- |
| a.       | Seleciona a opção “Adicionar Professor”            |
| b.       | Preencher dados incorretamente                     |
| c.       | Clicar no botão buscar                             |
| d.       | Verificar se o sistema não mostra os professores   |

| Coluna 3 |                                                    |
| -------- | -------------------------------------------------- |
| a.       | Seleciona a opção “Adicionar Professor”            |
| b.       | Preencher dados incorretamente                     |
| c.       | Clicar no botão buscar                             |
| d.       | Verificar se o sistema não mostra os professores   |

| Coluna 4 |                                                    |
| -------- | -------------------------------------------------- |
| a.       | Seleciona a opção “Adicionar Professor”            |
| b.       | Preencher dados incorretamente                     |
| c.       | Clicar no botão buscar                             |
| d.       | Verificar se o sistema informa que dados<br>obrigatórios não foram fornecidos e<br>solicita que os mesmos sejam fornecidos   |

# Buscar professor

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                       |
| --------- | --------------- | --------------------- |
| Cenário 2 | Fluxo Principal | Fluxo alternativo 4.a |

### Pré-Condição do Roteiro
| Pré-condição do roteiro     |
| --------------------------- |
| professor cadastrado        |
| nome - cleiton silva        |
| Registrocbj - 1234X         |
| cpf - 111.222.333-45        |
| email - Cleiton@gmail.com   |
| data nasc - 02 maio de 1990 |
| rg - 99.888.777-6           |
| orgão expe - SSP            |
| fone1 - 40028922            |
| fone2 - 44443333            |
| entidade - IEF              | 

### Tabela de Decisão
| Tabela decisão baseada nos casos de uso |                                                 |                                                         |
| --------------------------------------- | ----------------------------------------------- | ------------------------------------------------------- |
| id cenario                              | 1                                               | 2                                                       |
| nome                                    | válido                                          | válido                                                  |
| registro FPIJ                           | inválido                                        | inválido                                                |
| Buscar                                  | válido                                          | válido                                                  |
| pós condição                            | sistema retorna a lista de professores esperada | sistema informa que<br> nenhum professor foi encontrado |
| resultados obtidos                      | segue a pós condição.                           | sistema volta a lista vazia                             

### Roteiro de Testes

| roteiro coluna 1                         | roteiro coluna 2                        |
| ---------------------------------------- | --------------------------------------- |
| pré-condições atendidas                  | pré-condições atendidas                 |
| estar na tela main do sistema            | estar na tela main do sistema           |
| selecionar no menu "Buscar professor"    | selecionar no menu "Buscar professor"   |
| registro FPIJ recebe ""                  | registro FPIJ recebe ""                 |
| digtar nome do professor "Cleiton Silva" | digtar nome do professor "Maria Santos" |
| precionar botão buscar                   | precionar botão buscar                  |
| Verificar retorno                        | Verificar retorno                       |

# Atualizar professor

### Tabela de cenários baseada no Caso de Uso

| Cenário 1 | Fluxo Principal |                       |
| --------- | --------------- | --------------------- |
| Cenário 2 | Fluxo Principal | Fluxo alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo alternativo 6.b |

### Pré-Condição do Roteiro

| Pré-condição do roteiro     |
| --------------------------- |
| professor cadastrado        |
| nome - cleiton silva        |
| Registrocbj - 1234X         |
| cpf - 111.222.333-45        |
| email - Cleiton@gmail.com   |
| data nasc - 02 maio de 1990 |
| rg - 99.888.777-6           |
| orgão expe - SSP            |
| fone1 - 40028922            |
| fone2 - 44443333            |
| entidade - IEF              |

### Tabela de Decisão

| Tabela decisão baseada nos casos de uso |                                                                                   |                                                                |                                                                                   |                                                                                   |
| --------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| id cenario                              | 1                                                                                 | 2                                                              | 3                                                                                 | 4                                                                                 |
| nome                                    | inválido                                                                          | válido                                                         | inválido                                                                          | inválido                                                                          |
| registro FPIJ                           | válido                                                                            | inválido                                                       | válido                                                                            | válido                                                                            |
| Buscar                                  | válido                                                                            | válido                                                         | válido                                                                            | válido                                                                            |
| pós condição                            | Mensagem de confimação de<br>atualização de dados do professor                    | Mensagem de confimação de<br>atualização de dados do professor | Sistema alerta que dados<br> são inválidos                                        | Aba de cadastro fecha                                                             |
| resultados obitidos                     | No passo 'registro FPIJ recebe "1"' o sistema falha e não segue<br>com o esperado | segue a pós condição                                           | No passo 'registro FPIJ recebe "1"' o sistema falha e não segue<br>com o esperado | No passo 'registro FPIJ recebe "1"' o sistema falha e não segue<br>com o esperado |

### Roteiro de Testes

| roteiro coluna 1                                    | roteiro coluna 2                                    | roteiro coluna 3                                | roteiro coluna 4                                    |
| --------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------- |
| pré-condições atendidas                             | pré-condições atendidas                             | pré-condições atendidas                         | pré-condições atendidas                             |
| estar na tela main do sistema                       | estar na tela main do sistema                       | estar na tela main do sistema                   | estar na tela main do sistema                       |
| selecionar no menu "Atualizar Professor"            | selecionar no menu "Atualizar Professor"            | selecionar no menu "Atualizar Professor"        | selecionar no menu "Atualizar Professor"            |
| registro FPIJ recebe "1"                            | registro FPIJ recebe ""                             | registro FPIJ recebe "1"                        | registro FPIJ recebe "1"                            |
| deixar nome do professor ""                         | digtar nome do professor "Maria Santos"             | deixar nome do professor ""                     | deixar nome do professor ""                         |
| precionar botão buscar                              | precionar botão buscar                              | precionar botão buscar                          | precionar botão buscar                              |
| Verificar retorno se tem o CLEITON SILVA            | Verificar retorno se tem o CLEITON SILVA            | Verificar retorno se tem o CLEITON SILVA        | Verificar retorno se tem o CLEITON SILVA            |
| clicar no CLEITON SILVA                             | clicar no CLEITON SILVA                             | clicar no CLEITON SILVA                         | clicar no CLEITON SILVA                             |
| Alterar nome da rua para "rua janeiro"              | Alterar fone 2 para 88993322                        | Alterar nome da rua incorretamente<br>"@#$RU23" | deixar todos os campos vazios                       |
| Alterar numero para 123                             | clicar em atualizar                                 | Alterar numero incorretamente "$$$"             | clicar em atualizar                                 |
| Bairro para "centro"                                | verificar se a mensagem de confirmação<br> apareceu | clicar em atualizar                             | verificar se a mensagem de confirmação<br> apareceu |
| clicar em atualizar                                 |                                                     | verificar se a mensagem de erro<br> apareceu    |                                                     |
| verificar se a mensagem de confirmação<br> apareceu |                                                     |                                                 |                                                     |

# Adicionar Entidade

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                       |
| --------- | --------------- | --------------------- |
| Cenário 2 | Fluxo Principal | Fluxo alternativo 5.a |
| Cenário 3 | Fluxo Principal | Fluxo alternativo 5.b |

### Pré-Condição do Roteiro

| Pré-condição do roteiro   |
| ------------------------- |
| Entidade cadastrado       |
| nome -  IEF               |
| CNPJ - 03.777.708/0001-80 |
| Tel 1 - 24488865          |
| Tel 2- 23420865           |

### Tabela de Decisão

| Tabela decisão baseada nos casos de uso |                                                   |                                            |                                                              |
| --------------------------------------- | ------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------ |
| id cenario                              | 1                                                 | 2                                          | 3                                                            |
| Entidade                                | válido                                            | inválido                                   | inválido                                                     |
| CNJP                                    | válido                                            | inválido                                   | inválido                                                     |
| Tel 1                                   | válido                                            | válido                                     | inválido                                                     |
| Tel 2                                   | válido                                            | válido                                     | inválido                                                     |
| Cadastrar                               | válido                                            | válido                                     | válido                                                       |
| pós condição                            | Mensagem de confimação de<br>cadastro de entidade | Sistema alerta que dados<br> são inválidos | Sistema alerta que dados<br>obrigatórios não foram atendidos |
| resultados obitidos                     | segue a pós condição                              | Confirma cadastro<br>mesmo incorretamente  | Confirma cadastro<br>mesmo incorretamente                    |

### Roteiro de Testes
| roteiro coluna 1                                    | roteiro coluna 2                             | roteiro coluna 3                             |
| --------------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| estar na tela main do sistema                       | estar na tela main do sistema                | estar na tela main do sistema                |
| selecionar no menu "Cadastrar entidade"             | selecionar no menu "Cadastrar entidade"      | selecionar no menu "Cadastrar entidade"      |
| digitar nome - IEF                                  | digitar nome - 40028922                      | digitar nome - ""                            |
| digitar CNPJ - 03.777.708/0001-80                   | digitar CNPJ - $#%@¨¨¨¨                      | digitar CNPJ - ""                            |
| digitar Tel 1 - 24488865                            | digitar Tel 1 - 24488865                     | digitar Tel 1 - ""                           |
| digitar Tel 1 - 23420865                            | digitar Tel 1 - 23420865                     | digitar Tel 1 - ""                           |
| clicar em cadastrar                                 | clicar em cadastrar                          | clicar em cadastrar                          |
| verificar se a mensagem de confirmação<br> apareceu | verificar se a mensagem de erro<br> apareceu | verificar se a mensagem de erro<br> apareceu |


# Buscar Entidade

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                       |
| --------- | --------------- | --------------------- |
| Cenário 2 | Fluxo Principal | Fluxo alternativo 4.a |

### Pré-Condição do Roteiro
| Pré-condição do roteiro   |
| ------------------------- |
| Entidade cadastrado       |
| nome -  IEF               |
| CNPJ - 03.777.708/0001-80 |
| Tel 1 - 24488865          |
| Tel 2- 23420865           |

### Tabela de Decisão
| Tabela decisão baseada nos casos de uso |                                               |                                                         |
| --------------------------------------- | --------------------------------------------- | ------------------------------------------------------- |
| id cenario                              | 1                                             | 2                                                       |
| nome                                    | válido                                        | inválido                                                |
| Buscar                                  | válido                                        | válido                                                  |
| pós condição                            | sistema retorna a lista de entidades esperada | sistema informa que<br> nenhuma entidade foi encontrada |
| resultados obtidos                      | segue a pós condição.                         | sistema volta a lista vazia                             |

### Roteiro de Testes

| roteiro coluna 1                     | roteiro coluna 2                     |
| ------------------------------------ | ------------------------------------ |
| pré-condições atendidas              | pré-condições atendidas              |
| estar na tela main do sistema        | estar na tela main do sistema        |
| selecionar no menu "Buscar Entidade" | selecionar no menu "Buscar Entidade" |
| digtar nome do Entidade "IEF"        | digtar nome do Entidade "FEI"        |
| precionar botão buscar               | precionar botão buscar               |
| Verificar retorno positivo           | Verificar retorno negativo           |

# Atualizar entidade

### Tabela de cenários baseada no Caso de Uso
| Cenário 1 | Fluxo Principal |                       |
| --------- | --------------- | --------------------- |
| Cenário 2 | Fluxo Principal | Fluxo alternativo 6.a |
| Cenário 3 | Fluxo Principal | Fluxo alternativo 6.b |

### Pré-Condição do Roteiro
| Pré-condição do roteiro   |
| ------------------------- |
| Entidade cadastrado       |
| nome -  IEF               |
| CNPJ - 03.777.708/0001-80 |
| Tel 1 - 24488865          |
| Tel 2- 23420865           |

### Tabela de Decisão
| Tabela decisão baseada nos casos de uso |                                                      |                                                      |                                                              |
| --------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------ |
| id cenario                              | 1                                                    | 2                                                    | 3                                                            |
| Entidade                                | válido                                               | válido                                               | válido                                                       |
| Cadastrar                               | válido                                               | válido                                               | válido                                                       |
| pós condição                            | Mensagem de confimação de<br>atualização de entidade | Mensagem de confimação de<br>atualização de entidade | Sistema alerta que dados<br>obrigatórios não foram atendidos |
| resultados obitidos                     | segue a pós condição                                 | segue a pós condição                                 | Confirma cadastro<br>mesmo incorretamente                    |
### Roteiro de Testes
| roteiro coluna 1                        | roteiro coluna 2                        | roteiro coluna 3                        |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| pré-condições atendidas                 | pré-condições atendidas                 | pré-condições atendidas                 |
| estar na tela main do sistema           | estar na tela main do sistema           | estar na tela main do sistema           |
| selecionar no menu "Atualizar Entidade" | selecionar no menu "Atualizar Entidade" | selecionar no menu "Atualizar Entidade" |
| digtar nome do Entidade "IEF"           | digtar nome do Entidade "IEF"           | digtar nome do Entidade "IEF"           |
| clica em entidade "IEF"                 | clica em entidade "IEF"                 | clica em entidade "IEF"                 |
| atualiza tel 1 - 40028922               | atualiza CNPJ - $$$$                    | deixa CNPJ - Tel1 e tel2 vazios ""      |
| preciona botão aualizar                 | preciona botão aualizar                 | preciona botão aualizar                 |
| Verificar retorno positivo              | Verificar retorno negativo              | Verificar retorno negativo              |