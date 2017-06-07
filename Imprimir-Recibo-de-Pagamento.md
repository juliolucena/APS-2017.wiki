### DESCRIÇÃO
Imprimir o recibo de pagamento dos boletos

### ATORES
1. Funcionários dos caixas do financeiro
2. Diretoria

### PRÉ-CONDIÇÕES
1. O aluno ter feito o pagamento da mensalidade
2. Aluno ter alguma mensalidade para pagar

### FLUXO PRINCIPAL
1. Usuário efetua a baixa da mensalidade no sistema
2. Seleciona a forma de pagamento 
3. Usuário recebe o pagamento do aluno
4. Sistema mostra que o pagamento foi efetuado
5. Sistema mostra o recibo de pagamento 
6. Usuário imprimi o recibo de pagamento 
7. Sistema imprimi o relatório

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 1 - {Passo 1}**
1. Usuário não tem impressora instalada
2. Sistema valida RN1

### ESTRUTURA DE DADOS
***{Entidade 1}***
1. {Campo 1}
2. {Campo 2}
3. {Campo 3}

### REGRA DE NEGÓCIO
1. RN1 - Validar se a impressora instalada está ligada e disponível para impressão
