

## 1. Introdução

**Ator Principal:** Aluno

**Descrição:** Este caso de uso descreve os procedimentos para o registro do histórico do aluno no sistema.

## 2. Pré-condições


1)	Usuário possui o perfil “Aluno” ;

2)	Operação disponível nos seguintes casos:

    2.1	O usuário está logado;

    2.2	O usuário ainda não possui histórico registrado;


## 3. Fluxo de Execução


### 3.1 Fluxo Básico

1) O sistema apresenta duas opções para inserir o histórico;

2) O usuário opta por inserir manualmente;

    2.1 Ponto de Extensão: [UC 02 : Recuperar Histórico do MW] (https://github.com/ComposiTeam/gradPlanner/wiki/UC-02-:-Recuperar-Hist%C3%B3rico-do-MW)

3) O usuário informa quantos semestres possui completos;

4) O sistema apresenta seis possibilidades de inserção de disciplinas para cada semestre que o aluno informou no Passo 3 [ [RN06] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn06---hist%C3%B3rico-de-cada-disciplina);


    4.1 Fluxo Alternativo: O usuário registra disciplinas a mais [FA4.1]

4) O usuário insere o histórico de todas as matérias que já realizou;

5) O usuário opta por confirmar as informações

6) O usuário salva o histórico;

    8.1 Fluxo Alternativo: O usuário cancela a operação.


4) O sistema apresenta uma mensagem de sucesso referente à inclusão do histórico [ [RN07] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn07---mensagem-de-sucesso).

5) O caso de uso é encerrado.

### 3.2 Fluxos Alternativos


#### FA4.1 - O usuário registra disciplinas a mais 

1) O usuário clica em 	"Adicionar mais disciplinas";

2) O sistema apresenta novos campos para adição da disciplina;

3) O sistema volta para o passo 4.

#### FA8.1 - O usuário cancela a operação

1) O usuário cancela a operação;

2) O sistema solicita que o usuário confirme o interesse em cancelar a operação [ [RN08] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn08---cancelar-opera%C3%A7%C3%A3o);



## 4. Protótipo de Interface

![oi](https://upload.wikimedia.org/wikipedia/commons/thumb/7/71/UML_Use_Case_diagram.svg/2000px-UML_Use_Case_diagram.svg.png)