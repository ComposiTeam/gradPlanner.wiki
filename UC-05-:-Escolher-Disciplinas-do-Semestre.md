

### 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso descreve os procedimentos para o sistema conseguir organizar as atividades de acordo com as disciplinas que o aluno esta

### 2. Pré-condições

1.	Usuário possui o perfil “Aluno” ;
2.	Operação disponível nos seguintes casos:

     2.1 O usuário está logado

### 3. Fluxo de Execução
O caso de uso se inicia quando o estudante seleciona que deseja iniciar o planejamento de atividades.

### 3.1 Fluxo Básico

1. O aluno seleciona a opção de Gerenciar Atividades
2. O sistema retorna uma tela de adicionar as disciplinas que o aluno está cursando
3. O aluno preenche os campos com as informações de cada disciplina que ele está cursando e pressiona Definir Disciplinas. [[FE01]](https://github.com/ComposiTeam/gradPlanner/wiki/UC-05-:-Escolher-Disciplinas-do-Semestre#fe01---o-estudante-tenta-adicionar-uma-disciplina-repetida) [[RN03]](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn03--adi%C3%A7%C3%A3o-de-disciplinas)
4. O sistema retorna uma mensagem de sucesso da operação para o aluno.

### 3.2 Fluxos Alternativos

### 3.3 Fluxos de Exceção

### [FE01] - O estudante tenta adicionar uma disciplina repetida.

1. O aluno seleciona a opção de Gerenciar Atividades
2. O sistema retorna uma tela de adicionar as disciplinas que o aluno está cursando.
3. O aluno preenche os campos com informação de disciplina repetida.
4. O sistema retorna uma mensagem de erro, informando que mais de uma disciplina igual está sendo cadastrada.

### 4. Protótipo de Interface