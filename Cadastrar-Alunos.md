### NOME
Cadastro de alunos.

### DESCRIÇÃO
Efetuar cadastro de alunos no sistema.

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Ter realizado CDU [Cadastro de Disciplinas](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastro de Alunos"
2. Sistema abre a tela de cadastro
3. Usuário preenche as informações necessárias
4. Usuário clica no botão "Salvar"
5. Sistema válida (RN1, RN2)

### FLUXOS ALTERNATIVOS
**Alternativa ao passo 5 - {Passo 5}**
1. Sistema válida o CEP do endereço informado

### ESTRUTURA DE DADOS
**ALUNO**
1. Nome
2. RG
3. CPF
4. Data de Nascimento
5. Nome do Pai
6. Nome da Mãe
7. Endereço
8. Telefones

### REGRA DE NEGÓCIO
1. RN1 - Endereço é obrigatório
2. RN2 - Telefones de contato é obrigatório

