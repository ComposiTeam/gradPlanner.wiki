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

1) O sistema apresenta as informações a serem preenchidas para a inclusão dos dados do matrícula web. 

2) O Aluno preenche as informações solicitadas.

3) O sistema confirma os dados preenchidos.

    3.1 Fluxo Alternativo: O usuário cancela a operação;
    3.2 Fluxo Alternativo: Dados com informações inválidas;
    3.3 Fluxo Alternativo: E-mail já existente.

4) O sistema apresenta uma mensagem de sucesso referente à inclusão

5) O caso de uso é encerrado.

### 3.1 Fluxos Alternativos: 

### 3.2 Fluxos de Exceção
##### [FE01] Dados com informações inválidas 
* No passo 3.1.5 o sistema verifica se uma ou mais informações estão de acordo com os critérios de formato e/ou obrigatoriedade e exibe uma mensagem ao Aluno com o(s) campo(s) que foi/foram informado(s) incorretamente. O sistema retorna ao passo 2.1.1. 

##### [FE02] E-mail já existente 
* No passo 2.1.5. O sistema verifica se já existe um email cadastrado e informa uma mensagem de erro ao Oficial Superior. O sistema retorna ao passo 2.1.1.