### DESCRIÇÃO
Efetuar o lançamentos das notas das avaliações dos alunos

### ATORES
1. Professores

### PRÉ-CONDIÇÕES
1. Ter avaliações com notas prontas para serem lançadas
2. Ter alunos com notas

### FLUXO PRINCIPAL
1. Professor acessa sistema 
2. Professor lança todas as notas dos alunos
3. Sistema confirma o lançamento de notas

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 2**
1. Notas poderão ser apenas de 0 até 10
2. Nenhum campo poderá ficar em branco
3. Sistema valida RN1

### ESTRUTURA DE DADOS
***PROFESSORES***
1. NOME
2. MATÉRIA 
3. BIMESTRE
4. NOME DA AVALIAÇÃO

### REGRA DE NEGÓCIO
1. RN1 - Validar se a nota do aluno é >= 0 e <= do que 10
