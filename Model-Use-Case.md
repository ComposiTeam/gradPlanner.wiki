# 1. Introdução

## 1.1 Finalidade

Este documento apresenta uma descrição dos principais usuários do sistema, casos de uso e como ambos se interagem.

## 1.2 Definições, Acrônimos e Abreviações

Vide documento [Glossário](https://github.com/ComposiTeam/gradPlanner/wiki/Glossary)

# 2. Usuários do sistema

## 2.1 Atores

Um ator pode ser a representação e uma pessoa, organização, programa de computador, hardware ou software, que possua um comportamento e esteja interagindo com o sistema (Cockburn, 2001. Página 53).

Os principais atores do GradPlanner estão representados na tabela a seguir:

|Nome| Descrição |
|:---:|:--------:|
|Aluno de Graduação Veterano|O aluno veterano é o principal usuário do sistema, dado que o processo de matrícula é voltado à ele.|
|Aluno de Graduação Calouro|O aluno calouro usufrui de funcionalidades do sistema voltadas ao planejamento do semestre, visto que calouros não podem mexer na grade horária sem o auxílio de um coordenador.|
|Aluno de Graduação| O aluno de Graduação é uma generalização do Aluno Calouro e do Aluno Veterano, trazendo nesse ator as funcionalidades em comum dentre eles.|
|Professor de Graduação|Os professores podem estar fornecendo uma descrição detalhada da abordagem de uma disciplina.|

# 3 Modelo de Casos de Uso

Encontra-se na figura abaixo a modelagem dos casos de uso e a interação dos atores com eles de todo o sistema.

![Use Case Model All Actors and Use Cases](https://github.com/ComposiTeam/Imagens/blob/master/UseCaseModel/big_use_case_model.png)

#4 Descrição dos Use Cases



### Categoria: Planejamento

Ator: Aluno

|Caso de Uso| Breve Descrição |
|:---------:|:---------------:|
|[UC 01 :  Registrar Histórico] (https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico)| O aluno deve registrar seu histórico para poder usar determinadas funcionalidades.|
|[UC 02 : Recuperar Histórico do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02-:-Recuperar-Hist%C3%B3rico-do-MW)| O histórico do MatriculaWeb é recuperado de forma automática. |
|[UC 03 : Simular IRA](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03-:-Simular-IRA)| O cálculo do IRA é feito baseado no histórico.|
|[UC 04 : Sugerir Grade Horária](https://github.com/ComposiTeam/gradPlanner/wiki/UC-04-:-Sugerir-Grade-Hor%C3%A1ria)| O sistema sugere uma grade horária para o usuário. |
|[UC 05 : Inserir Grade Atual](https://github.com/ComposiTeam/gradPlanner/wiki/UC-05-:-Inserir-grade-atual)| O usuário informa quais disciplinas estão sendo cursadas nesse semestre. |


### Categoria: Feedbacks

Ator: Professor


|Caso de Uso| Breve Descrição |
|:---------:|:---------------:|
|[UC 01: Incluir feedback de professor](https://github.com/ComposiTeam/gradPlanner/wiki/Incluir-feedback-de-Professor) | Professor escreve um feedback sobre determinada disciplina.|
| [UC 02: Alterar feedback de professor](https://github.com/ComposiTeam/gradPlanner/wiki/Alterar-Feedback-de-Professor)| Professor altera um feedback escrito por ele sobre uma disciplina.|
|[UC 03: Excluir feedback de professor](https://github.com/ComposiTeam/gradPlanner/wiki/Excluir-Feedback-de-Professor)| Professor exlui feedback escrito por ele sobre uma disciplina.|

Ator: Aluno


|Caso de Uso| Breve Descrição |
|:---------:|:---------------:|
|[UC 04: Compartilhar experiências de disciplina](https://github.com/ComposiTeam/gradPlanner/wiki/Compartilhar-experi%C3%AAncias-de-disciplina)| Alunos veteranos compartilham opiniões sobre determinada disciplina.|

### Categoria: Comunicação


Ator: Aluno

|Caso de Uso| Breve Descrição |
|:---------:|:---------------:|
|[UC 01 : Enviar Mensagem](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01-:-Enviar-Mensagem)| Uma mensagem é enviada para diversas plataformas de comunicação cadastradas de um mesmo estudante, facilitando a comunicação nos trabalhos em grupo.|

### Categoria: Básico

Ator: Sistema

|Caso de Uso| Breve Descrição |
|:---------:|:---------------:|
|[UC 01: Cadastrar usuário](https://github.com/ComposiTeam/gradPlanner/wiki/UC-01:-Registrar-usu%C3%A1rio)|Usuários devem estar devidamente cadastrados e logados para acessar as funcionalidades da aplicação. |
|[UC 02: Registrar Dados do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-02:-Registrar-Dados-do-Matr%C3%ADcula-Web)| O usuário insere as informações de matrícula e senha para o sistema para que seja feita a migração dos dados de forma automática.|
|[UC 03: Retirar Dados do MW](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03:-Retirar-Dados-do-MW)| O sistema retira as informações das disciplinas do MatriculaWeb.|
|[UC 04: Obter Conquistas](https://github.com/ComposiTeam/gradPlanner/wiki/%5BUC-04%5D:-Obter-Conquistas)| Os usuários à partir de participações, histórico e dentre outros recebe conquistas na rede social. |
|[UC 05: Visualizar disciplina](https://github.com/ComposiTeam/gradPlanner/wiki/Visualizar-disciplina)| Os usuários podem visualizar as informações sobre determinada disciplina, que inclui feedbacks e classificações de professores e alunos. |
