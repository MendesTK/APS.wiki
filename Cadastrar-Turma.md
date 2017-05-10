### NOME
Cadastro de Turmas

### DESCRIÇÃO
Efetuar cadastro de turmas no sistema.

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter executado CDU [Cadastrar Curso](Cadastrar-Curso)
2. Ter executado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastro de turma"
2. Sistema mostra consulta de turmas já cadastradas
3. Usuário clica no botão "Cadastrar"
4. Sistema abre a tela de cadastro
5. Usuário preenche as informações
6. Usuário clica no botão salvar
7. Sistema valida regra de negócio (RN1, RN2)
8. Sistema exibe mensagem "Informação salva com sucesso"0

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7**
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe mensagem "Nome da turma deve ter 5 caracteres"

**Alternativa ao passo 3 - {Passo 3}**
1. {Passo 1}
2. {Passo 2}
3. {Passo 3}

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. ANO
3. SALA
4. DISCIPLINA
5. [CURSO](Cadastrar-Curso)

### REGRA DE NEGÓCIO
1. RN1 - Validar nome da turma (tamanho mínimo, não permitir duplicado)
2. RN2 - 
3. {Regra 3}