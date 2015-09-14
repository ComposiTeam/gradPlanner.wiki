| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|18/08|Identificação das classes conceituais|Tainara|
|_0.2_|05/09|Adição de associações e atributos| Tainara|
|_0.3_|06/09|Identificação dos tipos dos atributos| Tainara|
|_1.0_|12/09|Revisão do artefato| Todos|

## 1. Introdução

Este documento ter como finalidade a identificação das classes conceituais, seus atributos e associações tornando claro o vocabulário e os conceitos do sistema.

## 2. Casos de Uso Aplicáveis

O modelo de domínio disposto neste documento se aplica aos cenários dos casos de uso:

Categoria: Planejamento

* [UC 01 :  Registrar Histórico] (https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico)
* [UC 02 : Recuperar Histórico do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02-:-Recuperar-Hist%C3%B3rico-do-MW)
* [UC 03 : Simular IRA](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03-:-Simular-IRA)
* [UC 04 : Sugerir Grade Horária](https://github.com/ComposiTeam/gradPlanner/wiki/UC-04-:-Sugerir-Grade-Hor%C3%A1ria)
* [UC 05 : Inserir Grade Atual](https://github.com/ComposiTeam/gradPlanner/wiki/UC-05-:-Inserir-grade-atual)

Categoria: Feedbacks

* [UC 04: Compartilhar experiências de disciplina](https://github.com/ComposiTeam/gradPlanner/wiki/Compartilhar-experi%C3%AAncias-de-disciplina)

Categoria: Comunicação

* [UC 01 : Enviar Mensagem](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01-:-Enviar-Mensagem)

Categoria: Básico

* [UC 01: Cadastrar usuário](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01:-Registrar-usu%C3%A1rio)
* [UC 02: Registrar Dados do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02:-Registrar-Dados-do-Matr%C3%ADcula-Web)
* [UC 03: Retirar Dados do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03:-Retirar-Dados-do-MW)
* [UC 05: Visualizar disciplina](https://github.com/ComposiTeam/gradPlanner/wiki/Visualizar-disciplina)


## 3. Classes conceituais 

Foram identificadas seis classes conceituais importantes para o sistema:

|Classe Conceitual|Descrição|
|----------------|---------------------------------------------|
|Aluno|Comporta todas as informações do aluno como dados pessoais e histórico (exceto o histórico de cada disciplina que cursou).|
|Curso|Traz as informações básicas sobre o curso o qual o aluno está vinculado.|
|Matriz Curricular|Indica qual é a modalidade de cada disciplina para cada curso.|
|Feedback|Comentários dos alunos a cerca de cada disciplina|
|Disciplina|Matérias ofertadas no semestre|
|Histórico da Disciplina| O histórico de cada disciplina é uma das informações mais importantes do sistema.|

## Modelo de Domínio

![](https://github.com/ComposiTeam/Imagens/blob/master/DomainModel/DomainModelv.1.0.png)

