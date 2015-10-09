## 1. Introdução

Define os princípios e o raciocínio para atribuir responsabilidades (fazer e conhecer) de objetos;

## 2. Padrões Identificados


Princípios identificados e aplicados ao GradPlanner:
Criador - Especialista na Informação - Alta Coesão - Baixo Acoplamento - Controlador - Polimorfismo - Indireção - Fabricação ou Invençao Pura - Variações Protegidas 


## 3. Aplicação dos Padrões


#### Criador/Creator

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Quem deve ser responsável por criar uma instância de?|
|**Solução**||

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/Creator.png)

O todo é responsável pela criação das partes.

--- 

#### Especialista na Informação/Expert

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Quem deve ter a responsabilidade sob um dado comportamento?|
|**Solução**|Atribuir a responsabilidade ao especialista da informação.|

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/ExpertInvencaoPura.png)
get TAL informação
CalculadoraDeIRA contém informações necessárias e suficientes sobre Histórico e Menção. Portanto CalculadoraDeIRA tem a informação necessária para satisfazer a responsabilidade de Calcular o IRA.

Especialistas Parciais (Compartilham informações por troca de mensagens. )

---

#### Controlador

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Qual é o primeiro objeto além da camada de IU que recebe e coordena uma operação do sistema? ||
|**Solução**|Atribua a responsabilidade a uma classe que represente :
1- O sistema global;
2- Um cenário do caso de uso.||

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/DColabora%C3%A7%C3%A3oRegistrarHist%C3%B3rico.png)

Controlador de Caso de Uso: controla a execução de cada caso de uso.

---

#### Polimorfismo

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como tratar alternativas com base no tipo do objeto?||
|**Solução**|Atribuir a responsabilidade aos tipos de objeto (ou da classe) cujo comportamento varia por meio de operações polimórficas.||

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/Polimorfism.png)

Polimorfismo aplicado no projeto: métodos adicionarResultado, gerarHistorico, visualizarHistorico são sobrescritos. 

---

#### Invenção Pura

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Uma responsabilidade deve ser alocada a um objeto mas vai atrapalhar a Coesão ou o Acoplamento daquele objeto.||
|**Solução**|Atribuir um conjunto de responsabilidades altamente coeso a uma classe artificial ou de conveniência e que não represente um conceito do domínio do problema.||

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/ExpertInvencaoPura.png)

No “mundo real” não existe uma calculadora de IRA.


No “mundo real” não existe um Gerador de Grade.

---

#### Indireção

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como desacoplar os objetos (enfraquecer o acoplamento) e aumentar as chances de reutilização?||
|**Solução**|Utilizar um objeto intermediário entre dois (ou mais) objetos.||

![](https://github.com/ComposiTeam/Imagens/blob/master/GRASP/DColabora%C3%A7%C3%A3oRegistrarHist%C3%B3rico.png)

O objeto transcriptOfRecordsService é intermediário entre o Bean e a DAO. Oferece uma proteção para o objeto cliente de futuras variações no objeto que está sendo utilizado. 


Classes responsáveis por estabelecer uma comunicação entre os objetos de domínio e o banco de dados, diminui-se o acoplamento entre a camada de domínio e de serviços

---

#### Variações Protegidas

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como projetar objetos, subsistemas e sistemas de modo que as variações ou a instabilidade nesses elementos não tenham impacto indesejável sobre outros elementos?||
|**Solução**|Identificar pontos de variação ou instabilidade previsíveis e atribuir responsabilidades para criar uma interface estável em torno deles.||

---

#### Ocultação da Estrutura

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**||
|**Solução**||

Este princípio estabelece restrições sobre quais objetos um método deve enviar mensagens. 

Um método só pode enviar mensagens para os seguintes objetos: 
O próprio objeto (this ou self).  
Um parâmetro do método.  Um atributo de this.
Um elemento de uma coleção que seja um atributo de this. 
Um objeto criado dentro do método. 

---

#### Alta Coesão

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como manter os objetos bem focados, com propósitos claros, gerenciáveis e com acoplamento baixo?|
|**Solução**|Atribuir responsabilidades de forma que a coesão permaneça alta, sempre avaliando as alternativas. ||

A aplicação do Padrão Especialista resultou na Alta Coesão

---

#### Baixo Acoplamento

| | Descrição | Exemplo |
|:-----------:|:--------------------------------------------------------------------------------------------------:|:-------------:|
|**Problema**|Como apoiar a baixa dependência, o baixo impacto de modificações e o aumento de reutilização? ||
|**Solução**|Atribuir responsabilidades.|

---

## 4. Referências

Faculdade UnB Gama. Slides: Desenho de Software - Aulas 13 B e 16. Professora Milene Serrano.