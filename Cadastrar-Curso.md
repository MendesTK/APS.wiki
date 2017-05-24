### NOME
Cadastro de Cursos

### DESCRIÇÃO
Realizar o cadastro de cursos no sistema.

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastro de Cursos"
2. Sistema exibe os cursos já cadastrados
3. Usuário clica em "Cadastrar"
4. Sistema abre a tela de cadastro
5. Usuário preenche as informações necessárias
6. Usuário clica no botão "Salvar"
7. Sistema válida regra de negócio (RN1)
8. Sistema exibe mensagem "Curso cadastrado com sucesso"

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 7 - {Passo 7}**
1. Sistema válida as disciplinas informadas.

### ESTRUTURA DE DADOS
**CURSO**
1. Nome
2. Disciplinas

### REGRA DE NEGÓCIO
1. RN1 - É obrigatório informar as disciplinas do curso

