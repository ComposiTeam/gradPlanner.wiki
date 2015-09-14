

### 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso descreve os procedimentos para o sistema conseguir organizar as atividades de acordo com as disciplinas que o aluno está cursando no semestre atual.

### 2. Pré-condições

1.	Usuário possui o perfil “Aluno” ;
2.	Operação disponível nos seguintes casos:

     2.1 O usuário está logado

### 3. Fluxo de Execução
O caso de uso se inicia quando o estudante seleciona que deseja iniciar o Gerenciamento de Atividades.

### 3.1 Fluxo Básico

1. O aluno seleciona a opção de Gerenciar Atividades
2. O sistema retorna uma tela de adicionar as disciplinas que o aluno está cursando com uma lista de 6 linhas, onde cada linha representa uma disciplina a ser adicionada.
3. O aluno seleciona através de dropdowns em cada linha, as disciplinas que deseja adicionar como cursando e clica em Definir Disciplinas. [FA01](https://github.com/ComposiTeam/gradPlanner/wiki/UC-05-:-Inserir-Grade-Atual#fa01---o-aluno-deseja-adicionar-mais-uma-disciplina-%C3%A0-lista)
4. O sistema retorna uma mensagem de sucesso da operação para o aluno e apresenta a grade horária para ele.

### 3.2 Fluxos Alternativos

### [FA01] - O aluno deseja adicionar mais uma disciplina à lista.
1. O aluno seleciona a opção de adicionar mais uma disciplina.
2. O sistema dispõe mais uma linha com um dropdown para que seja adicionada mais uma disciplina.
3. O sistema volta para o passo 4 do fluxo básico.


### 4. Protótipo de Interface

### 4.1 Protótipo Fluxo básico
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/gerenciar_atividades.png)

### 4.2 Protótipo Fluxo Alternativo
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/adicionar_disciplina.png)