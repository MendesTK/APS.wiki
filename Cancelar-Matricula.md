### NOME
Cancelamento de Matrícula

### DESCRIÇÃO
Realizar o cancelamento da matrícula de alunos

### ATORES
1. Funcionário da Secretária 
2. Coordenador

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastrar Alunos](Cadastrar-Alunos)

### FLUXO PRINCIPAL
1. Usuário busca pelo aluno no sistema
2. Usuário abre o cadastro do aluno
3. Usuário seleciona a opção "Cancelar Matrícula"
4. Usuário preenche as informações necessárias
5. Usuário clica em "Cancelar Matrícula"
6. Sistema válida (RN1)
7. Sistema pergunta "Deseja mesmo cancelar a matrícula para o aluno X?"
8. Usuário seleciona "Sim"
9. Sistema exibe mensagem "Pré-cancelamento da matrícula realizado com sucesso! Aguarde a confirmação da coordenação."
10. Sistema realiza o pré-cancelamento da matrícula

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 6 - {Validação da RN1}**
1. Usuário não informa o motivo do cancelamento
2. Sistema exibe mensagem "É obrigatório informar o motivo do cancelamento da matrícula"
3. Sistema não realiza o pré-cancelamento da matrícula

**Alternativa ao passo 7 - {Confirmação do Cancelamento}**
1. Sistema pergunta "Deseja mesmo cancelar a matrícula para o aluno X?"
2. Usuário seleciona "Não"
3. Sistema não realiza o pré-cancelamento da matrícula

### ESTRUTURA DE DADOS
**Cancelamento de Matrícula**
1. Informe o motivo do cancelamento da matrícula

### REGRA DE NEGÓCIO
1. RN1 - É obrigatório informar o motivo do cancelamento da matrícula
2. RN2 - É necessário a aprovação do coordenador

