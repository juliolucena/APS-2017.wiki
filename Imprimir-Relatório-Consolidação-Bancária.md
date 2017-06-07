### DESCRIÇÃO
Realizar a impressão do relatório de consolidação bancária

### ATORES
1. Funcionários do Financeiro
2. Diretoria

### PRÉ-CONDIÇÕES
1. Ter a integração entre o sistema da empresa e o extrato disponibilizado pelo banco
2. Ter um aluno para realizar a integração

### FLUXO PRINCIPAL
1. Usuário finaliza a integração bancária
2. Sistema mostra tela de impressão de relatórios
3. Usuário seleciona o relatório desejado
4. Usuário seleciona a opção "imprimir"
5. Sistema imprimi o relatório

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 5**
1. Usuário não tem impressora instalada
2. Relatório não estar nos formatos desejados
3. Sistema valida RN1

### ESTRUTURA DE DADOS
***{Entidade 1}***
1. {Campo 1}
2. {Campo 2}
3. {Campo 3}

### REGRA DE NEGÓCIO
1. RN1 - Validar se a impressora instalada está ligada e disponível para impressão
