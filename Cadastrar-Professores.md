### NOME
Cadastro de Professores

### DESCRIÇÃO
Efetuar o cadastro dos professores no sistema.

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastro de Disciplinas](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Professor"
2. Sistema abre a tela de cadastro
3. Usuário preenche as informações necessárias
4. Usuário clica no botão "Salvar"
5. Sistema válida regra de negócio (RN1, RN2)

### ESTRUTURA DE DADOS
**PROFESSOR**
1. Nome
2. CPF
3. RG
4. Endereço
5. Disciplina exercida pelo professor
6. Turno(s)

### REGRA DE NEGÓCIO
1. RN1 - Validar CPF do professor.
2. RN2 - Disciplina exercida pelo professor deve estar cadastrada no sistema.