### NOME
Mudança de Enturmação

### DESCRIÇÃO
Realizar a transferência de enturmação de alunos já enturmados

### ATORES
1. Secretária
2. Coordenador

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastrar Alunos](Cadastrar-Alunos)
2. Ter realizado CDU [Cadastrar Turmas](Cadastrar-Turmas)
3. Ter realizado CDU [Enturmação do Aluno](Enturmar-Aluno)

### FLUXO PRINCIPAL
1. Usuário pesquisa pelo aluno no sistema
2. Usuário abre o cadastro do aluno selecionado
3. Usuário seleciona opção "Mudança de Enturmação"
4. Usuário preenche o motivo da mudança de enturmação
5. Usuário pesquisa pelas turmas no sistema
6. Usuário seleciona a nova turma do aluno
7. Usuário clica em "Reenturmar"
8. Sistema válida (RN1)
9. Sistema exibe mensagem "Aluno pré-reenturmado com sucesso! Aguarde a aprovação da coordenação"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 8 - {Validação da RN1}**
1. Usuário não preenche o motivo da reenturmação
2. Sistema exibe mensagem "É obrigatório informar o motivo da reenturmação"
3. Sistema não reenturma o aluno

### ESTRUTURA DE DADOS
**REENTURMAÇÃO**
1. Motivo da mudança da enturmação
2. Aluno
3. Nova turma

### REGRA DE NEGÓCIO
1. RN1 - É obrigatório informar o motivo da mudança de turma
2. RN2 - O coordenador deve aprovar a reenturmação
