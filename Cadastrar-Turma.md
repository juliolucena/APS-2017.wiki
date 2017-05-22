### DESCRIÇÃO
Cadastrar a turma

### ATORES
1. Secretária
2. Diretor

### PRÉ-CONDIÇÕES
1. Ter alunos suficientes para fechar uma turma

### FLUXO PRINCIPAL
1. Usuário acessa o link "Cadastrar Turma"
2. Sistema mostra tela de cadastro
3. Usuário insere os dados da turma no sistema
4. Usuário salva as informações
5. Sistema valida regra de negócio RN1
6. Sistema informa que está o cadastro foi realizado

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 5**
1. Usuário não preenche o nome da turma
2. Sistema valida RN1
3. Mínimo de 15 alunos por turma

### ESTRUTURA DE DADOS
TURMA
1. NOME
2. PROFESSORES
3. ALUNOS

### REGRA DE NEGÓCIO
1. RN1 - Validar dados da turma(Conferir todos os dados obrigatórios: Nome, Alunos, Professores, Salas)

