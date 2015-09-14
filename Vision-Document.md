**Documento de Visão**

***

Histórico da Revisão

| Data| Versão| Descrição| Autor|
|:---:|:-----:|:--------:|:----:|
| 31/08/2015| 1.0| Criação do Documento| Felipe Sampaio|
| 31/08/2015| 1.1| Escrita da introdução, Análise do Problema| Felipe Sampaio|
| 04/09/2015| 1.2| Descrição dos Envolvidos, Usuários e Matriz de Rastreabilidade dos Requisitos| Felipe Sampaio|
| 05/09/2015| 1.3| Visão geral do produto| Felipe Sampaio|

***

Índice Analítico

***

# 1. Introdução

Atualmente o serviço de matrícula da Universidade de Brasília se dá por meio de uma aplicação web chamada MatriculaWeb. O MatriculaWeb é a interface utilizada pelos estudantes não só durante o período de matrícula, mas muitas vezes determinadas consultas ou outros serviços devem ser disponibilizados na aplicação, como visualização de grade horária, índice de rendimento acadêmico, histórico escolar, trancamento de disciplinas, consulta de ofertas de disciplinas, e dentre outros. A aplicação atualmente disponiliza dessas informações, que poderiam ser melhor aproveitadas pelos estudantes, onde possivelmente estariam se planejando melhor em toda a sua graduação, seja no processo de matrícula,  atividades do semestre, compartilhamento de inforamações/experiências, objetivando um melhor rendimento dos mesmos nos semestres decorrentes.

## 1.1 Escopo

O escopo do GradPlanner está centrado na resolução de problemas de planejamento dos estudantes durante o semestre. 
As funcionalidades do produto serão voltadas à melhoria do rendimento acadêmico dos alunos, que a partir da concepção do produto GradPlanner, poderão usufruir de funcionalidades que dão suporte em planejamento e compartilhamento de experiências.

## 1.2 Definições, Acrônimos e Abreviações

As definições, acrônimos e terminologias gerais de todo os projeto encontram-se no documento Glossário do Projeto.

## 1.3 Referências


## 1.4 Visão Geral

Esse documento de visão está dividido em seções específicas que determinam: Escopo do projeto, Problema, Descrição e Resumo dos envolvidos, Necessidades dos usuários, Características do Sistema, Requisitos Funcionais e Não Funcionais.


# 2. Posicionamento

## 2.1 Descrição do Problema

O problema a ser tratado pela solução técnica é que os estudantes estão com indisponibilidade de informações relevantes que se referem à matrícula em disciplinas e com a falta de organização e planejamento acabam obtendo um mal aproveitamento do semestre. As causa-raízes desse problema estão descritas na imagem à seguir, que foi montada à partir de um diagrama de Fishbone.

![](https://github.com/ComposiTeam/Imagens/blob/master/Visao/problema.png)

# 3. Descrições dos Envolvidos e Usuários

Nesta seção será apresentado quem são os envolvidos no projeto, será especificado o que eles representam e quais são suas responsabilidades. 

## 3.1 Resumo dos Envolvidos
A tabela abaixo apresenta quem são os envolvidos, traz uma breve descrição sobre eles e quais são suas devidas responsabilidades no projeto:

| Nome| Descrição| Responsabilidades|
|:---:|:--------:|:----------------:|
| Aluno de Graduação| Os alunos de graduação são os maiores fornecedores de requisitos e são esses que participarão de todo o desenvolvimento desde a elicitação à concepção do produto.| Fornecer requisitos funcionais e não funcionais, validar o produto, negociar mudanças, negociar o escopo.|
| Desenvolvedores| Os desenvolvedores do GradPlanner devem ter conhecimento do que é possível ou não agregar à ferramenta procurando desenvolver uma interface que possua excelência em usabilidade para seus usuários.|Implementar a solução e negociar o escopo. |
| Analista de Requisitos| O analista de requisitos tem como papel principal elicitar, compreender e analisar todos os requisitos que o sistema deve atender.| Elicitar requisitos funcionais e não funcionais, negociar o escopo. | 
| Desenvolvedores MatriculaWeb| Os desenvolvedores do MatriculaWeb colaborativamente devem disponibilizar informações que agregarão funcionalidades a aplicação buscando melhorar a utilidade do produto para o cliente.|  Disponibilizar informações. |

Tabela 1: Descrição e Responsabilidade dos envolvidos.

## 3.2 Resumo dos usuários

A tabela abaixo apresenta os possíveis usuários da solução, uma breve descrição do seu perfil, descrição de suas responsabilidades e os stakeholders que os representam.

| Nome| Descrição| Responsabilidades| Envolvidos|
|:---:|:--------:|:----------------:|:---------:|
| Aluno de Graduação Veterano| O aluno veterano é o principal usuário do sistema, dado que o processo de matrícula é voltado à ele. | | Aluno de Graduação|
| Aluno de Graduação Calouro| O aluno calouro usufrui principalmente de funcionalidades do sistema voltadas ao planejamento do semestre, visto que calouros não podem mexer na grade sem o auxílio de um coordenador.| | Aluno de Graduação|
| Professor de Graduação| Os professores podem estar fornecendo uma descrição detalhada da abordagem da disciplina.| | |

## 3.3 Principais necessidades dos Usuários ou dos Envolvidos

![](https://github.com/ComposiTeam/Imagens/blob/master/Visao/matriz_requisitos_1.png)
![](https://github.com/ComposiTeam/Imagens/blob/master/Visao/matriz_requisitos_2.png)
![](https://github.com/ComposiTeam/Imagens/blob/master/Visao/matriz_requisitos_3.png)

# 4 Visão Geral do Produto

## 4.1 Perpectiva do Produto

O GradPlanner tem as características fundamentais de uma rede social entre estudantes de graduação, com ferramentas que prestam auxílio em gestão, planejamento e rendimento acadêmico.

## 4.2 Resumo dos Recursos

| Recurso | Benefício para o cliente |
|:-------:|:------------------------:|
|Apresentar de forma real a dificuldade de determinada disciplina e feedbacks de alunos veteranos e professores| O estudante possuiŕa uma real visão da dificuldade e qual o esforço necessário para determinada disciplina.|
|Calculadora ágil de cálculo do IRA| Projeções de melhoria de rendimento acadêmico poderão ser realizadas mais facilmente.|
|Gerar grade horária | Grades horárias otimizadas em aproveitamento de tempo serão geradas.|
|Enviar mensagem para todas as plataformas de comunicação| A comunicação em trabalhos em grupos será facilitada.|