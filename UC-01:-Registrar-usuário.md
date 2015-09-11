# 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso é utilizado por todos os alunos que queiram ter acesso ao sistema e suas funcionalidades

# 2. Pré-condições


Não há pré-condicões para utilizar esse caso de uso.

# 3. Fluxo de Execução



## 3.1 Fluxo Básico

* 3.1.1 Este caso de uso é iniciado quando um aluno escolhe se cadastrar.
* 3.1.2 O sistema apresenta o formulário mínimo de cadastro requisitando os dados do aluno. 
* 3.1.3 O Aluno preenche as informações solicitas.
* 3.1.4 O Aluno escolhe preencher dados complementares. [ [FA01] ] (https://github.com/ComposiTeam/gradPlanner/wiki/UC-02:-Registrar-usu%C3%A1rio#cadastrar-dados-complementares-fa01)
* 3.1.5 O sistema confirma os dados preenchidos. [ [FE01] ](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01:-Registrar-usu%C3%A1rio#fe01-dados-com-informa%C3%A7%C3%B5es-inv%C3%A1lidas) [ [FE02] ](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01:-Registrar-usu%C3%A1rio#fe02-valida%C3%A7%C3%A3o-cadastrar-email-j%C3%A1-existente) [RN01] 
* 3.1.6 O caso de uso é encerrado.

## 3.1 Fluxos Alternativos: 
#### [FA01] Cadastrar dados complementares 
  * O caso de uso cadastrar dados matricula web é utilizado.

## 3.2 Fluxos de Exceção
#### [FE01] Dados com informações inválidas 
* No passo 3.1.5 o sistema verifica se uma ou mais informações estão de acordo com os critérios de formato e/ou obrigatoriedade e exibe uma mensagem ao Aluno com o(s) campo(s) que foi/foram informado(s) incorretamente. O sistema retorna ao passo 2.1.1.

#### [FE02] Validação cadastrar email já existente
* No passo 2.1.5. O sistema verifica se já existe um email cadastrado e informa uma mensagem de erro ao Oficial Superior. O sistema retorna ao passo 2.1.1.
