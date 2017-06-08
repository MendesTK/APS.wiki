### NOME
Cadastro de notas

### DESCRIÇÃO
Realização do cadastro das notas dos alunos pelos professores

### ATORES
1. Professor

### PRÉ-CONDIÇÕES
1. Ter realizado CDU Cadastro de Atividades

### FLUXO PRINCIPAL
1. Usuário acessa o site da instituição
2. Usuário efetua login no sistema na área de professores
3. Usuário seleciona a turma que deseja cadastrar as notas
4. Usuário seleciona a atividade cadastrada
5. Usuário pesquisa pelo aluno dentro da atividade
6. Usuário abre a tela de cadastro de notas da atividade do aluno escolhido
7. Usuário insere as informações necessárias
8. Sistema válida (RN2, RN3)
9. Usuário clica em "Salva Alterações"
10. Sistema exibe mensagem "Informações Salva com Sucesso!"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 8 - {Validação da RN2}**
1. Usuário informa nota maior que 10
2. Sistema exibe mensagem "Informações inválidas, favor informar um número entre 0 a 10"
3. Sistema não efetua o cadastro da nota

**Alternativa ao passo 8 - {Validação da RN3}**
1. Usuário informa nota menor que 0
2. Sistema exibe mensagem "Informações inválidas, favor informar um número entre 0 a 10"
3. Sistema não efetua o cadastro da nota

### ESTRUTURA DE DADOS
**Notas da Atividade**
1. Informe a nota obtida pelo aluno X

### REGRA DE NEGÓCIO
1. RN1 - Login no sistema é obrigatório
2. RN2 - Não é permitido informar notas maior que 10
3. RN3 - Não é permitido informar notas menor que 0
