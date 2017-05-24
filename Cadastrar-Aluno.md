 ### DESCRIÇÃO 
Efetuar o cadastro do aluno no sistema

### ATORES
1. Secretária 

### PRÉ-CONDIÇÕES

### FLUXO-PRINCIPAL
1. Acessar opção de consulta de alunos
2. Sistema abre tela para consulta
3. Usuário clica na opção de Cadastrar Aluno
4. Sistema abre a tela de cadastro
5. Usuário preenche as informações
6. Usuário clica no botão de salvar
7. Validação das regras de negócio pelo sistema
8. Sistema confirma cadastro com sucesso


### FLUXOS ALTERNATIVOS
Alternativa ao passo 5.
1. Usuário não preencheu todos os campos
2. Valida RN1
3. Mensagem "Deve preencher todos os campos"

### ESTRUTURA DE DADOS
**(Disciplina)**
1. Nome
2. Sexo
3. Idade
4. RG
5. CPF
6. Endereço Completo
7. Nome do(a) responsável
8. Telefone para contato
9. E-mail

### REGRAS-DE-NEGOCIO
1. R1 - Valida preenchimento de todos os campos