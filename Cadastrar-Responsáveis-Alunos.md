### DESCRIÇÃO
Cadastrar os Responsáveis dos alunos

### ATORES
1. Secretária
2. Diretoria

### PRÉ-CONDIÇÕES
1. Responsável ter um aluno para ser cadastrado 

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastrar Responsável-Aluno"
2. Sistema mostra tela de cadastro
3. Usuário insere os dados do responsável no sistema
4. Usuário salva as informações
5. Sistema valida regra de negócio RN1
6. Sistema informa que está o cadastro foi realizado

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 5**
1. Usuário não preenche o CPF do responsável pelo aluno
2. Sistema valida RN1
3. CPF deve conter apenas números
4. Deve conter nome do aluno no cadastro do responsável

### ESTRUTURA DE DADOS
RESPONSÁVEL PELO ALUNO
1. NOME
2. ENDEREÇO
3. CPF
4. RG
5. TELEFONE
6. DADOS DE PAGAMENTO DO ALUNO

### REGRA DE NEGÓCIO
1. RN1 - Validar dados do responsável do aluno(Conferir todos os dados obrigatórios: Nome, CPF, Endereço)

