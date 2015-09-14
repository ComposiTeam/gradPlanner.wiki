## 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso é utilizado por todos os alunos que queiram ter acesso ao sistema e suas funcionalidades

## 2. Pré-condições


Não há pré-condicões para utilizar esse caso de uso.

## 3. Fluxo de Execução



### 3.1 Fluxo Básico

1) Este caso de uso é iniciado quando um aluno escolhe se cadastrar.

2) O sistema apresenta o formulário mínimo de cadastro requisitando os dados do aluno. 

3) O Aluno preenche as informações solicitas.

4) O Aluno escolhe preencher dados complementares. [ [FA01] ] (https://github.com/ComposiTeam/gradPlanner/wiki/UC-01:-Registrar-usu%C3%A1rio#fa01-cadastrar-dados-complementares)

5) O sistema confirma os dados preenchidos. 





  5.1 Fluxo de Exceção: Dados com informações inválidas  [FE5.1];





  5.2 Fluxo de de Exceção: E-mail já existente [FE5.2]; 

6) O caso de uso é encerrado.

### 3.1 Fluxos Alternativos: 


### 3.2 Fluxos de Exceção
#### FE5.1 - Dados com informações inválidas 

No passo 3.1.5 o sistema verifica se uma ou mais informações estão de acordo com os critérios de formato e/ou obrigatoriedade e exibe uma mensagem ao Aluno com o(s) campo(s) que foi/foram informado(s) incorretamente. O sistema retorna ao passo 2.1.1.

#### FE5.2 - Validação cadastrar email já existente
 
No passo 2.1.5. O sistema verifica se já existe um email cadastrado e informa uma mensagem de erro ao Oficial Superior. O sistema retorna ao passo 2.1.1.
