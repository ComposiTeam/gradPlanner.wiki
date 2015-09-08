

### 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso descreve os procedimentos para o sistema realizar a escolha das disciplinas a serem incluídas na matrícula para o aluno.

### 2. Pré-condições
O histórico escolar do aluno deve estar devidamente disponível para o sistema de forma que seja possível identificar as matérias que o aluno deva cursar e as matérias pendentes para sua formação.


1.	Usuário possui o perfil “Aluno” ;
2.	Operação disponível nos seguintes casos:

     2.1 O usuário está logado

     2.2 O usuário já possui o histórico escolar registrado.

### 3. Fluxo de Execução

### 3.1 Fluxo Básico
1. O aluno preenche as informações de número de créditos que deseja cursar e os horários que deseja cursar as disciplinas e clica em "Gerar grade horária".
2. O sistema verifica as matérias já cursadas pelo aluno e retorna as possíveis disciplinas que podem ser cursadas.

### 3.2 Fluxos Alternativos
1. O aluno preenche as informações de número de créditos que deseja cursar e os horários que deseja cursar as disciplinas e clica em "Gerar grade horária".
2. O sistema não obtém as informações do histórico escolar do aluno e exibe uma mensagem de erro para que essas informações sejam devidamente fornecidas.
3. O sistema endereça o aluno para a página de cadastro do histórico escolar.

### 4. Protótipo de Interface