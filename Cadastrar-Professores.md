### DESCRIÇÃO
Cadastrar os professores 

### ATORES
1. Secretária
2. Diretoria

### PRÉ-CONDIÇÕES
1. Ter curso disponível para o professor atuar

### FLUXO PRINCIPAL
1. Usuário acessa a tela de login
2. Usuário realiza login 
3. Usuário acessa a tela de cadastro de professores
4. Usuário insere os dados do professor no sistema
5. Usuário salva as informações 
6. Sistema valida regra de negócio RN1
7. Sistema informa que está o cadastro foi realizado

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 6**
1. Usuário não preenche o CPF do professor
2. Sistema valida RN1
3. CPF do professor deve conter apenas números
4. Professor sem matéria cadastrada 

### ESTRUTURA DE DADOS
PROFESSOR
1. NOME
2. CPF
3. RG
4. E-MAIL
5. EXPERIENCIA DE MATÉRIA

### REGRA DE NEGÓCIO
1. RN1 - Validar dados do professor (Conferir todos os dados obrigatórios: Nome, CPF, Especialidade)

