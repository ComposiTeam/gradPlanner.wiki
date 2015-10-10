## 1. Introdução

Um padrão de projeto define os princípios e o raciocínio para atribuir responsabilidades de objetos. 
O padrão **GRASP** (abreviatura do inglês “General Responsibility Assignment Software Patterns”) é utilizado neste projeto como ferramenta para dominar conceitos importantes Projeto Orientado a Objetos e aplicar de modo a atribuir responsabilidades com objetivos específicos.

## 2. Padrões Identificados


Princípios identificados e aplicados ao _GradPlanner_:

* Criador;
* Especialista na Informação;
* Alta Coesão;
* Baixo Acoplamento;
* Controlador;
* Polimorfismo;
* Indireção;
* Invençao Pura;
* Variações Protegidas.


## 3. Aplicação dos Padrões


#### Criador/Creator

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Quem deve ser responsável por criar uma nova instância de uma classe?|Quem deve criar um resultado?|
|**Solução**|Atribuir à classe B a responsabilidade de criar a classe A (em condições específicas)|Histórico cria Resultados|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/Creator.png)

Histórico (o todo) é responsável pela criação de Resultados (as partes). 

--- 

#### Especialista na Informação/Expert

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Quem deve ter a responsabilidade sob um dado comportamento?|Quem deve ter a responsabilidade de calcular o IRA?|
|**Solução**|Atribuir a responsabilidade ao especialista da informação.|CalculadoraDeIRA deve calcular o IRA|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/ExpertInvencaoPura.png)

_CalculadoraDeIRA_ contém informações necessárias e suficientes sobre _Histórico_ e _Menção_. Portanto _CalculadoraDeIRA_ tem a informação necessária para satisfazer a responsabilidade de calcular o IRA.
As classes Histórico e Menção são Especialistas Parciais (compartilham informações por troca de mensagens).

---

#### Controlador

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Qual é o primeiro objeto além da camada de IU que recebe e coordena uma operação do sistema? |Qual deve ser o primeiro objeto a receber as operações de registro de histórico (Register Transcript)? |
|**Solução**|Atribua a responsabilidade a uma classe que represente : 1- O sistema global; 2- Um cenário do caso de uso.|_RegisterTranscriptOfRecordsBean_ recebe as operações do sistema.|

![](https://github.com/ComposiTeam/Imagens/blob/master/ColaborationDIagrams/DColabora%C3%A7%C3%A3oRegistrarHist%C3%B3rico.png)

A classe _RegisterTranscriptOfRecordsBean_ é controladora do caso de uso [Registrar Histórico](https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico). Ela controla a execução deste caso de uso.

---

#### Polimorfismo

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como tratar alternativas com base no tipo do objeto?|Como tratar alternativas de se registrar o histórico?|
|**Solução**|Atribuir a responsabilidade aos tipos de objeto (ou da classe) cujo comportamento varia por meio de operações polimórficas.|HistóricoRecuperado e HistóricoManual implementam funções polimórficas.|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/Polimorfism.png)

Polimorfismo aplicado no projeto: métodos adicionarResultado, gerarHistorico, visualizarHistorico são sobrescritos. 

---

#### Invenção Pura

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Uma responsabilidade deve ser alocada a um objeto mas vai atrapalhar a Coesão ou o Acoplamento daquele objeto.|Histórico poderia ser responsável por calcular o Ira. Grade poderia ser responsável por gerar grades.|
|**Solução**|Atribuir um conjunto de responsabilidades altamente coeso a uma classe artificial ou de conveniência e que não represente um conceito do domínio do problema.|Classes específicas (CalculadoraDeIRA e GeradorDeGradde) recebem essas responsabilidades.|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/ExpertInvencaoPura.png)
![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/InvencaoPura.png)

No “mundo real” não existe uma Calculadora de IRA bem como, não existe um Gerador de Grade. Não se tratam de classes do domínio, mas de suporte a estas.

---

#### Indireção

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como desacoplar os objetos (enfraquecer o acoplamento) e aumentar as chances de reutilização?|Como desacoplar transcriptOfRecordsBean e a DAO?|
|**Solução**|Utilizar um objeto intermediário entre dois (ou mais) objetos.|Utilizar o objeto intermediário TranscriptOfRecordsService|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/DColabora%C3%A7%C3%A3oRegistrarHist%C3%B3rico.png)

O objeto transcriptOfRecordsService é intermediário entre o Bean e a DAO. Oferece uma proteção para o objeto cliente de futuras variações no objeto que está sendo utilizado. "Classes responsáveis por estabelecer uma comunicação entre os objetos de domínio e o banco de dados, diminui-se o acoplamento entre a camada de domínio e de serviços".

---
### Demais Princípios
 
Os demais princípios _GRASP_ não foram identificados explicitamente neste projeto. Eles são resultado da aplicação dos padrões anteriores.

* Variações Protegidas
* Ocultação da Estrutura
* Alta Coesão
* Baixo Acoplamento

## 4. Referências

Faculdade UnB Gama. Slides: Desenho de Software - Aulas 13 B e 16. Professora Milene Serrano.