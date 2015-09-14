### Histórico de Versões

| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|04/09|Identificação do fluxo básico|Tainara|
|_0.2_|06/09|Inserção dos demais tópicos|Tainara|
|_1.0_|12/09|Revisão do documento| Tainara|

### 1. Introdução

**Ator Principal:** Aluno 

**Descrição:** Este caso de uso descreve os procedimentos para que o usuário possa realizar simulações e projeções do valor do seu [IRA](https://github.com/ComposiTeam/gradPlanner/wiki/Glossary#i) de modo a ter previsões e possível maior controle do seu desempenho ao longo do curso de graduação.

### 2. Pré-condições


1)	Usuário possui o perfil “Aluno” ;

2)	Operação disponível nos seguintes casos:

   2.1)	O usuário está logado;
    
   2.2)	O sistema MW está disponível;

   2.3)	O histórico do aluno já deve estar disponível no sistema conforme possibilitam os casos de uso: [UC 01 :  Registrar Histórico] (https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico) e [UC 02 : Recuperar Histórico do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02-:-Recuperar-Hist%C3%B3rico-do-MW)

### 3. Fluxo de Execução

### 3.1 Fluxo Básico

1) O usuário seleciona a opção Simular IRA;

2) O sistema solicita que o aluno insira o nome da disciplina e da menção que deseja simular;

3) O usuário informa tais dados;

4) O sistema realiza o cálculo;

5) O sistema mantém informado o usuário sobre o andamento do processo;

6) O sistema informa que o processo foi concluído;

7) O sistema exibe o resultado do cálculo.

8) O caso de uso é encerrado.

### 3.2 Fluxos Alternativos

Nenhum fluxo alternativo é possível neste caso de uso.

#### 4. Pós Condições

* As informações do histórico do aluno estarão disponíveis para utilização na [simulação do IRA](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03-:-Simular-IRA)

### 5. Protótipo de Interface