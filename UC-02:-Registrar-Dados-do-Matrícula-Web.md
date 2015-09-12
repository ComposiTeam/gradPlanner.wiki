## 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso é utilizado pelo aluno quando este deseja registrar seus dados do MW no sistema.

## 2. Pré-condições

1)	Usuário possui o perfil “Aluno” ;

2)	Operação disponível nos seguintes casos:

    2.1	O usuário está logado;

    2.2	O usuário ainda não possui seus dados do MW registrados.

## 3. Fluxo de Execução

### 3.1 Fluxo Básico

Este caso de uso é iniciado quando um Aluno escolhe a opção registrar dados do matricula Web.

1) O sistema apresenta as informações a serem preenchidas para a inclusão dos dados do MW [ [RN05] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn05---hist%C3%B3rico-de-cada-disciplina). 

2) O Aluno preenche as informações solicitadas.

    2.1 Fluxo Alternativo: O usuário cancela a operação [FA2.1];

3) O sistema confirma os dados preenchidos.

    3.1 Fluxo de Exceção: Dados com informações inválidas  [FE3.1];

    3.2 Fluxo de de Exceção: E-mail já existente [FE3.2];

4) O sistema apresenta uma mensagem de sucesso referente à inclusão [ [RN07] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn07---mensagem-de-sucesso).

5) O caso de uso é encerrado.

### 3.1 Fluxos Alternativos: 

#### FA2.1 - O usuário cancela a operação

1) O usuário cancela a operação;

2) O sistema solicita que o usuário confirme o interesse em cancelar a operação [ [RN08] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn08---cancelar-opera%C3%A7%C3%A3o);

3) O usuário confirma;

4) O sistema redireciona-se para a página inicial;

5) Este fluxo alternativo é encerrado.


### 3.2 Fluxos de Exceção


#### FE3.1 - Dados com informações inválidas 

O sistema verifica se uma ou mais informações estão de acordo com os critérios de formato e/ou obrigatoriedade e exibe uma mensagem ao aluno com o(s) campo(s) que foi/foram informado(s) incorretamente. O sistema retorna ao passo 2.

#### FE3.2 - E-mail já existente

O sistema verifica se já existe um e-mail cadastrado e informa uma mensagem de erro [ [RN09] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn09---mensagem-de-erro). O sistema retorna ao Passo 2 do fluxo principal.