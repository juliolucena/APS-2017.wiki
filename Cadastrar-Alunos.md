### DESCRIÇÃO
Cadastrar Alunos no Sistema

### ATORES
1. Secretária
2. Atendentes

### PRÉ-CONDIÇÕES
1. Cadastrar responsável pelo aluno

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastrar Aluno"
2. Sistema mostra tela de cadastro
3. Usuário insere os dados do aluno no sistema
4. Usuário salva as informações
5. Sistema valida regra de negócio RN1
6. Sistema informa que está o cadastro foi realizado

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 5**
1. Usuário não preenche o CPF do aluno
2. Sistema valida RN1
3. CPF deve conter apenas números

### ESTRUTURA DE DADOS
ALUNO
1. NOME
2. ENDEREÇO
3. CPF
4. RG
5. TELEFONE
6. DADOS DE PAGAMENTO

### REGRA DE NEGÓCIO
1. RN1 - Validar dados do aluno (Conferir todos os dados obrigatórios: Nome, CPF, Endereço)
