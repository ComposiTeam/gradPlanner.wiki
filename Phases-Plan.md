| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|18/08|Versão inicial do cronograma|Tainara|
|_0.2_|03/09|Pequenas correções| Tainara|
|_1.0_|12/09|Revisão do documento| Tainara|
###1. Introdução

O documento Plano de Iteração descreve os detalhes das iterações do projeto GradPlanner. Neste documento estão abordadas as variáveis de tempo e escopo de atividades; são elas: tarefas, iterações, fases, artefatos, casos de uso, sprints e objetivos. É apresentado o cronograma utilizado para orientação e organização da equipe.

A partir deste planejamento iterativo, a aplicação do Processo Unificado Ágil de Craig Larman é percebido pela equipe e por aqueles que a acompanharem. 

#### 1.1 Visão Geral

Este projeto foi idealizado para que comporte a aplicação de variados padrões de projeto visando o aprendizado dos alunos envolvidos na disciplina de Desenho de Software da Universidade de Brasília do curso de Engenharia de Software. A literatura principal utilizada é o livro "Utilizando UML e Padrões" de Craig Larman. Nele, é definido um processo de desenvolvimento cujo aspecto principal da discussão gira em torno da análise e projeto orientados a objetos (A/P00). A intenção é que se crie um software bem projetado, robusto e manutenível, usando tecnlogias orientadas a objetos (LARMAN, 2007).

A abordagem ágil para o **Processo Unificado** é utilizada, dada sua natureza flexível. Deste modo, o projeto é composto por iterações que trazem além do projeto, incrementos de software. Este projeto será composto por três fases: Concepção, Elaboração e Construção.

O foco da fase de concepção estará na verificação da viabilidade do projeto onde serão utilizadas ferramentas para tal investigação. Não se trata de uma fase de "requisitos" como seria em um ciclo de vida cascata. O projeto não é interrompido caso todos os requisitos não tenham sido identificados. De igual modo, a elaboração também não é uma fase restrita aos requisitos. Seu objetivo central está na implementação da arquitetura central e mitigação dos riscos identificados na fase anterior. 

Na fase de Construção este projeto estará focado em aplicar padrões GRASP e GOF de modo à guiar a atribuição de responsabilidades a objetos (LARGMAN, 2007; pg. 295).

#### 1.2 Critérios de Avaliação para Execução das Atividades

### 2. Iterações



| Fase | Objetivo |Iteração | Casos de Uso | Artefatos Iniciados | Artefatos Refinados | Período |
|-------|--------------------------------|-------------|--------|----------------|----------------|------------|
|_Concepção_| Conceber o escopo do produto, a visão e o caso de negócio|01||[Phases Plan](Phases Plan), [Vision Document](Vision Document), [Glossary](Glossary)||14/08 a 21/08|
|||02||[Main Involved Requests](Main Involved Requests), [Supplementary Specifications] (Supplementary Specifications), [Model Use Case](Model Use Case), [Business Rules](Business Rules)|[Glossary](Glossary), [Vision Document](Vision Document)|21/08 a 28/08|
|_Elaboração_|Testar e programar a arquitetura de alto risco; Estabilizar os requisitos;  Mitigar ou retirar os riscos|03||[Domain Model](Domain Model), [Project Model](Project Model)|[Vision Document](Vision Document), [Glossary](Glossary), [Model Use Case](Model Use Case), [Supplementary Specifications] (Supplementary Specifications)|28/08 a 04/09|
|||04||[Data Model](Data Model),[Test Model](Test Model),[Prototypes](Prototypes)|[Domain Model](Domain Model), [Project Model](Project Model)|04/09 a 11/09|

###3. Cronograma

|Fase|Iteração|Atividade| Responsável |
|--------|------|---------------------------------------------------|----------|---------|
|Concepção|01|Definir tema do projeto|Todos|
|||Selecionar ferramentas e tecnologias|Gustavo|
|||Elaborar cronograma|Tainara|
|||Identificar o problema (Fishbone)|Felipe|
|||Planejar gerenciamento do projeto|Todos|
||02|Elaborar questionário para os alunos|Gustavo e Tainara|
|||Interpretar respostas recebidas|Tainara|
|||Identificar regras de negócio|Tainara|
|||Modelar os casos de uso|Gustavo|
|||Identificar requisitos não-funcionais|Tainara|
|Elaboração|03|Especificar casos de uso|Gustavo, Felipe e Tainara|
|||Elaborar modelo de domínio|Tainara|
|||Elaborar diagrama de classes|Gustavo|
|||Elaborar digrama de interação||
|||Elaborar diagrama de pacotes||
||04|Produzir protótipos|Felipe|
|||Preparar power-point|Tainara|
|||Implementar caso de uso UC-01||
|||Refinar especificação de casos de uso|Felipe|

###4. Cronograma de Refinamentos

|Fase|Iteração|Artefato|Responsável|
|--------|------|---------------------------------------------------|----------|---------|
|Concepção|01|-|-|
||02|[Glossary](Glossary)|Gustavo|
|||[Vision Document](Vision Document)|Tainara|
|Elaboração|03|[Vision Document](Vision Document)|Gustavo|
|||[Glossary](Glossary)|Felipe|
|||[Model Use Case](Model Use Case)|Todos|
|||[Supplementary Specifications](Supplementary Specifications)|Tainara|
||04|[Domain Model](Domain Model)|Felipe|
|||[Project Model](Project Model)|Gustavo|

### 4. BurnDown

Será demonstrado, em iterações futuras, o gráfico de BurnDown dos casos de uso do sistema distribuído em iterações.

### 5. BurnUp

Será demonstrado, em iterações futuras, o gráfico de BurnUp dos casos de uso do sistema distribuído em iterações.


###6.  Referências

DOS SANTOS, Franciele Silva et. al. Plano de Iteração 2 do EOSystem v1.0, 2004. Disponível em: <www.cin.ufpe.br/~ibs2/arquivosTemporarios/PlanoIteraçao2.doc> Último acesso em 21 de agosto de 2015.