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