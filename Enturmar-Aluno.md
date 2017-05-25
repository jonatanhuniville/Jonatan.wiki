### DESCRIÇÃO 
Efetuar enturmação de aluno em alguma turma

### ATORES
1. Secretaria
2. Coordenador 


### PRÉ-CONDIÇÕES
1. Ter realizado o cadastro da turma
2. Ter realizado o cadastro do aluno

### FLUXO-PRINCIPAL
1. Usuário acessa a tela de enturmação
2. Sistema exibe a listagem de turmas do ano atual
3. Usuário seleciona turma
4. Sistema exibe alunos já enturmados na turma selecionada
5. Usuário seleciona pesquisa de alunos
6. Sistema mostra os alunos aptos a fazer parte da turma
7. Usuário seleciona aluno(s) a serem enturmados
8. Usuário clica em "enturmar"
9. Validar número máximo de alunos por turma
10. Validar se aluno tem pendencia na biblioteca
11. Validar se o aluno tem pendencia financeira
12. Sistema atualiza listagem de alunos na turma
13. Usuário seleciona opção "Finalizar"
14. Sistema atualiza listagem de turmas com contadores


### FLUXOS ALTERNATIVOS
Alternativa ao passo X
1. (Campo 1)
2. (Campo 2)
3. (Campo 3)

### ESTRUTURA DE DADOS
**(Entidade 1)**
1.[ALUNO] (Cadastrar_Aluno)
2. [Turma] (Cadastrar_Turma)
3. Data e Hora
4. Usuário

### REGRAS-DE-NEGOCIO
1. R1 - Validar número máximo de alunos por turma
2. R2 - Não permitir enturmação de aluno com pendencia na biblioteca
3. R3 - Não permitir enturmação de aluno com pendencia financeira
