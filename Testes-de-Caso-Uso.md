# Teste de Casos de Uso

Teste de caso de uso, com as tabelas de cenários e de decisão

## 1. E1: Adicionar Aluno

### 1.1 Tabela de Cenários

| **Cenário 1** | Fluxo principal |                        |
|---------------|-----------------|------------------------|
| **Cenário 2** | Fluxo principal | Fluxo alternativo 6.a  |
| **Cenário 3** | Fluxo Principal | Fluxo alternativo 6.b  |

### 1.2 Tabela de Decisão

|   Id Cenário   |                          1                         |                          2                         |                             3                            |
|:--------------:|:--------------------------------------------------:|:--------------------------------------------------:|:--------------------------------------------------------:|
| Dados do Aluno | Válidos                                            | Inválidos                                          | Incompleto                                               |
| Pós-condição   | Cadastro confirmado. Fornece carteira de afiliado  | Erro: Dados inválidos. Solicita correção dos dados | Erro: Dados incompletos. Solicita fornecimento dos dados |


### 1.3 Roteiro de Teste

#### 1.3.1 Cenário 1

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher os dado dos aluno no sistema
    - Selecionar a opção "Confirmar Cadastrado"
4. **Verificar** a confirmação do sistema acerca da filiação do aluno e o fornecimento do número de filiado

#### 1.3.2 Cenário 2

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher os dados do aluno no sistema com dados inválidos
    - Selecionar a opção "Confirmar Cadastrado"
4. **Verificar** o aviso do sistema acerca dos dados inválidos
5. **Verificar** se o sistema exibiu a tela de "Cadastrar Aluno"

#### 1.3.3 Cenário 3

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Cadastrar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher os dados do aluno no sistema com dados incompletos
    - Selecionar a opção "Confirmar Cadastrado"
4. **Verificar** o aviso do sistema acerca dos dados incompletos
5. **Verificar** se o sistema exibiu a tela de "Cadastrar Aluno"



## 2. E2: Atualizar Aluno


### 2.1 Tabela de Cenários

| **Cenário 1** | Fluxo principal |                        |
|---------------|-----------------|------------------------|
| **Cenário 2** | Fluxo principal | Fluxo alternativo 3.a  |
| **Cenário 3** | Fluxo principal | Fluxo alternativo 6.a  |
| **Cenário 4** | Fluxo Principal | Fluxo alternativo 6.b  |

### 2.2 Tabela de Decisão

|   Id Cenário   |  1   |  2   |   3  |   4  |
|:--------------:|:----:|:----:|:----:|:----:|
| Nº de Registro do Aluno | Informado | Não informado | Informado | Informado |
| Dados do Aluno | Válidos | Válidos | Inválidos | Incompleto |
| Pós-condição | Atualização confirmada. | O sistema retorna uma lista de possíveis alunos | Erro: Dados inválidos. Solicita correção dos dados | Erro: Dados incompletos. Solicita fornecimento dos dados |


### 2.3 Roteiro de Teste

#### 2.3.1 Cenário 1

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher o número de registro do aluno a ser atualizado
    - **Verificar** se o sistema exibiu os dados do aluno a ser atualizado
    - Preencher os novos dados do aluno no sistema
    - Selecionar a opção "Atualizar Dados"
4. **Verificar** a confirmação do sistema acerca da atualização do aluno

#### 2.3.2 Cenário 2

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Selecionar a opção "Procurar Aluno".
4. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher no sistema, os dados que ele já sabe sobre o aluno
    - Selecionar a opção "Buscar"
    - **Verificar** a lista de possiveis alunos que o sistema retornar
    - Selecionar o aluno que está procurando
5. **Verificar** se o sistema exibiu os dados do aluno a ser atualizado
6. Preencher os novos dados do aluno no sistema
7. Selecionar a opção "Atualizar Dados"
8. **Verificar** a confirmação do sistema acerca da atualização do aluno

#### 2.3.3 Cenário 3

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher o número de registro do aluno a ser atualizado
    - **Verificar** se o sistema exibiu os dados do aluno a ser atualizado
    - Preencher os novos dados do aluno no sistema com dados inválidos
4. **Verificar** o aviso do sistema acerca dos dados inválidos
5. **Verificar** se o sistema exibiu a tela de "Atualizar Aluno"


#### 2.3.4 Cenário 4

1. Assegure que o sistema foi iniciado e está na tela principal.
2. Selecionar a opção "Atualizar Aluno".
3. Após o sistema exibir a tela, o usuário deve:
    - **Verificar** se os campos estão vazios
    - Preencher o número de registro do aluno a ser atualizado
    - **Verificar** se o sistema exibiu os dados do aluno a ser atualizado
    - Preencher os dados do aluno no sistema com dados incompletos
4. **Verificar** o aviso do sistema acerca dos dados incompletos
5. **Verificar** se o sistema exibiu a tela de "Atualizar Aluno"

