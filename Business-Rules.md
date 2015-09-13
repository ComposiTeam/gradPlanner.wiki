### Histórico de Versões

| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|04/09|Identificação das regras de negócio|Tainara|
|_0.2_|06/09|Associação das regras de negócio aos casos de uso|Tainara|
|_0.3_|08/09|Identificação de demais regras de negócio|Gustavo|
|_1.0_|12/09|Revisão do documento| Tainara|

## 1. Introdução

Este documento descreve as principais formas de funcionamento do GradPlanner. Estas regras poderão ser referenciadas em um ou mais casos de uso.  

O público alvo deste artefato são: o cliente, a equipe de desenvolvimento e o(a) gerente de projeto.

## 2. Definições das Regras de Negócio

A tabela abaixo resume todas as regras de negócio do sistema.

|Regra| Título|
|--------|--------------------------------------------------|
|RN01|Dados do cadastro do usuário|
|RN02|Dados do Matrícula Web (MW)|


### RN01 – Dados do cadastro do usuário

A tabela abaixo apresenta as validações necessárias para o cadastro do aluno, ou seja, o mesmo deve possuir:

|Campo|Formato|Obrigatoriedade|Valor|
|-----------|----------------------|--------|----------------|
|Nome Completo|String de até 200 caracteres|Sim|-|
|Nome de usuário|String de até 20 caracteres|Sim|-|
|E-mail|String de até 150 caracteres (exemplo@email.com)|Sim|-|
|Confirmação de email|String de até 150 caracteres (deve ser igual ao e-mail)|Sim|-|
|Senha|String de até 20 caracteres|Sim|-|
|Confirmação de senha|String de até 20 caracteres (deve ser igual a senha)|Sim|-|
|CPF|Número de até 11 dígitos|Sim|-|
|Sexo|Caractere|Sim|Feminino/Masculino|-|
|Data de nascimento|Data|Sim|-|
|DDD principal|Número de 2 dígitos|Sim|-|
|Telefone principal|Número de até 9 dígitos|Sim|-|
|DDD secundário|Número de 2 dígitos|Não|-|
|Telefone secundário|Número de até 9 dígitos|Não|-|
|Curso de Graduação|String de até 20 dígitos|Sim|Engenharia de Software, Engenharia Eletrônica, Engenharia Aeroespacial, Engenharia Automotiva, Engenharia de Energia|

### RN02 - Dados do usuário do MW

A tabela abaixo apresenta as validações necessárias para o cadastro dos dados do MW do aluno, ou seja, o mesmo deve possuir:

|Campo|Formato|Obrigatoriedade|Valor|
|-----------|----------------------|--------|----------------|
|Número da matrícula|00/00000000|Sim|-|
|Senha do MW| String de 8 caracteres|Sim|-|

### RN03 – Adição de disciplinas

O estudante não pode adicionar uma disciplina que esteja indisponível, ou seja, o código da disciplina e o nome não estejam devidamente cadastrados na base de dados do MatriculaWeb.

### RN04 – Cálculo do IRA

O IRA será calculado a partir da seguinte fórmula:

![](https://github.com/ComposiTeam/Imagens/blob/master/Outros/FormulaIRA.png)

Onde:
DTb = número de disciplinas obrigatórias trancadas
DTp = número de disciplinas optativas trancadas
DC = número de disciplinas matriculadas (incluindo as trancadas)
Pi = peso da menção (SS=5, MS=4, MM=3, MI=2, II=1, SR=0)
Pei = período em que uma dada disciplina foi cursada, obedecendo à seguinte limitação: min { 6, período }
CRi = número de créditos de uma dada disciplina

### RN05 - Dados do MW solicitados

|Campo|Formato|Obrigatoriedade|Valor|
|-----------|----------------------|--------|----------------|
|Matrícula|String no formato 00/0000000|Sim|-|
|Senha| String de 8 caracteres|Sim|-|


### RN06 - Histórico de cada disciplina

Cada grupo de disciplinas de um semestre é separado por algum agrupador. Os seguintes campos são disponibilizados quanto a _cada _disciplina:

|Campo|Formato|Obrigatoriedade|Valor|
|-----------|----------------------|--------|----------------|
|*Nome*|String de até 20 caracteres|Sim|-|
|*Número de créditos*|Número com até dois dígitos|Sim|1,2,4,6,8,10,14 ou outros valores que possam ser inseridos pelo usuário|
|*Tipo*|String de até 20 caracteres|Sim|ML, OBG, OPT|
|*Menção final.*|Sigla com 2 caracteres|Sim| SR, II, MI, MM, MS, SS|


### RN07 - Mensagem de sucesso

Em caso de operações realizadas com êxito, o sistema deve informar através da seguinte mensagem: "Operação realizada com sucesso.".

### RN08 - Cancelar operação

No caso de o usuário desejar cancelar uma operação em andamento, ele será questionado se deseja realmente fazê-lo com a seguinte mensagem: "Deseja cancelar a operação?". Ela será seguida das opções de "Sim" ou "Não".

### RN09 - Mensagem de Erro

Em caso de erro em alguma operação, o sistema deverá informar o tipo do erro precedido pela mensagem: "Erro".

## REFERÊNCIAS

SISTEMAS DE INFORMAÇÃO FA7. Template de Especificação de Regras de Negócio.Disponível em: < https://fa7-estagio2-20101.googlecode.com/files/fa7%20-%20template%20-%20Especificacao%20de%20regra%20de%20negocio.doc>. Último acesso em 28 de agosto de 2015. 

