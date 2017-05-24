### NOME
Cadastro de Disciplina

### DESCRIÇÃO
Cadastrar as disciplinas no sistema.

### ATORES
1. Secretária

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Disciplina"
2. Sistema mostra as turmas já cadastradas
3. Usuário clica no botão "Cadastrar"
4. Usuário preenche as informações necessárias
5. Usuário clica no botão "Salvar"
6. Sistema válida regra de negócio (RN1, RN2)
7. Sistema exibe a mensagem "Disciplina cadastrada com sucesso!"


### FLUXOS ALTERNATIVOS
**Alternativa ao passo 6**
1. Sistema exibe mensagem "É necessário informar a carga horária"

### ESTRUTURA DE DADOS
**DISCIPLINA**
1. Nome da disciplina
2. Quais os anos que esta disciplina se aplica?
3. Professores da disciplina (Preenchido automaticamente)
4. Carga horária

### REGRA DE NEGÓCIO
1. RN1 - Carga horária é obrigatório
2. RN2 - Verificar nome da disciplina (Tamanho mínimo, não permitir duplicado)

