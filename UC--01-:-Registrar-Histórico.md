

### 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso descreve os procedimentos para 

### 2. Pré-condições


1)	Usuário possui o perfil “Aluno” ;

2)	Operação disponível nos seguintes casos:

    2.1	O usuário está logado;

    2.2	O usuário ainda não possui histórico registrado;


### 3. Fluxo de Execução



### 3.1 Fluxo Básico

1) O sistema apresenta duas opções para inserir o histórico [P1_1]:


    1.1 Fluxo Alternativo: Inserir manualmente;

    1.2 Fluxo Alternativo: Extrair do MW.


2) O usuário informa quantos semestres possui completos;

3) O sistema apresenta cinco possibilidades de inserção de disciplinas para cada semestre que o aluno informou no passo 2.  Cada grupo de disciplinas de um semestre é separado por algum agrupador. Os seguintes campos são disponibilizados quanto a cada disciplina:

* Número de créditos;
* Nome;
* Tipo;
* Menção final.


    3.1 Fluxo Alternativo: O usuário registra disciplinas a mais;

4) O usuário insere o histórico de todas as matérias que já realizou;

5) O usuário opta por prosseguir;

6) O sistema apresenta a opção de registrar monitorias e projetos que o aluno já realizou;

7) O usuário preenche o formulário (optativo);

8) O usuário salva o histórico;

    8.1 Fluxo Alternativo: O usuário cancela a operação.

    8.2 Fluxo Alternativo: O usuário volta para o cadastro do histórico. Passo 1.


### 3.2 Fluxos Alternativos

### 4. Protótipo de Interface

![oi](https://upload.wikimedia.org/wikipedia/commons/thumb/7/71/UML_Use_Case_diagram.svg/2000px-UML_Use_Case_diagram.svg.png)