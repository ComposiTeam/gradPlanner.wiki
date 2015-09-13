| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|04/09|Identificação do fluxo básico|Gustavo|
|_0.2_|06/09|Identificação das regras de negócio|Gustavo|
|_0.3_|08/09|Identificação dos fluxos de exceção|Gustavo|
|_0.4_|10/09|Pequenas correções| Tainara|
|_1.0_|12/09|Revisão do documento| Tainara|
|_2.0_|13/09|Protótipo de Interface| Felipe|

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

* Ponto de Extensão: [UC 02 : Recuperar Histórico do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02-:-Recuperar-Hist%C3%B3rico-do-MW)

3) O usuário informa quantos semestres possui completos;

4) O sistema apresenta seis possibilidades de inserção de disciplinas para cada semestre que o aluno informou no Passo 3 [ [RN06] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn06---hist%C3%B3rico-de-cada-disciplina);


    4.1 Fluxo Alternativo: O usuário registra disciplinas a mais [FA4.1]

4) O usuário insere o histórico de todas as matérias que já realizou;

5) O usuário opta por confirmar as informações

6) O usuário salva o histórico;

    6.1 Fluxo Alternativo: O usuário cancela a operação [FA6.1].


4) O sistema apresenta uma mensagem de sucesso referente à inclusão do histórico [ [RN07] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn07---mensagem-de-sucesso).

5) O caso de uso é encerrado.

### 3.2 Fluxos Alternativos


#### FA4.1 - O usuário registra disciplinas a mais 

1) O usuário clica em 	"Adicionar mais disciplinas";

2) O sistema apresenta novos campos para adição da disciplina;

3) O sistema volta para o passo 4.

#### FA6.1 - O usuário cancela a operação

1) O usuário cancela a operação;

2) O sistema solicita que o usuário confirme o interesse em cancelar a operação [ [RN08] ](https://github.com/ComposiTeam/gradPlanner/wiki/Business-Rules#rn08---cancelar-opera%C3%A7%C3%A3o);

3) O usuário confirma;

4) O sistema redireciona-se para a página inicial;

5) Este fluxo alternativo é encerrado.

## 4. Protótipo de Interface

### 4.1 Protótipo Fluxo Básico
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/inserir_manualmente.png)

### 4.2 Protótipo Ponto de Extensão
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/recuperar_historico.png)

### 4.3 Protótipo Adicionar mais disciplina
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/inserir_manualmente_mais_disciplinas.png)

### 4.4 Protótipo Cancelar Operação
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/cancelar_operacao.png)

