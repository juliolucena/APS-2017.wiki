### DESCRIÇÃO
Cadastrar disciplinas 

### ATORES
1. Secretária
2. Diretoria

### PRÉ-CONDIÇÕES
1. Possuir turma aberta
2. Possuir professores disponíveis

### FLUXO PRINCIPAL
1. Usuário acessa o sistema fazendo login com sua conta
2. Usuário acessa o link "Cadastrar Disciplinas"
3. Sistema mostra tela de cadastro de disciplinas
4. Usuário realiza todos os cadastros
5. Usuário confirma todos os dados no sistema
6. Sistema valida regra de negócio RN1

### FLUXOS ALTERNATIVOS
Alternativa ao passo 5
1. Usuário não preenche o nome do curso
2. Sistema valida RN1
3. Usuário não preenche professor responsável pela turma

### ESTRUTURA DE DADOS
TURMA

1. CURSO
2. MATÉRIAS
3. PROFESSORES

### REGRA DE NEGÓCIO
1. RN1 - Validar dados do aluno (Conferir todos os dados obrigatórios: Nome do curso, Professores, Matérias)
