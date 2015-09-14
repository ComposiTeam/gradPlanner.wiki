### Histórico de Versões

| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|04/09|Identificação do fluxo básico|Tainara|
|_0.2_|06/09|Inserção dos demais tópicos|Tainara|
|_1.0_|12/09|Revisão do documento| Tainara|

## 1. Introdução

**Atores Principais:** Aluno e Matricula Web Extrator.

**Descrição:** Este caso de uso descreve os procedimentos para que o sistema possa visualizar quais opções de grade horária ele possui para aquele semestre.

## 2. Pré-condições

1.	Usuário possui o perfil “Aluno” ;
2.	Operação disponível quando o usuário está logado.

## 3. Fluxo de Execução

Este caso de uso se inicia quando o usuário deseja receber sugestões de grades horárias para aquele semestre.

### 3.1 Fluxo Básico

1) No menu principal, o usuário solicita sugestão de grade horária;

2) O sistema verifica se o usuário já possui inserido o seu histórico no sistema;

   2.1) Caso o usuário ainda não tenha seus dados do histórico escolar inseridos no sistema, o caso de uso estende-se para o ponto de extensão: [UC 01 :  Registrar Histórico] (https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico).

3) O sistema informa que já possui o histórico escolar do aluno;

4) O aluno informa os horários em que possui disponíveis para as matérias;

5) O sistema fornece opções de grade para o aluno;

6) O caso de uso é encerrado.

### 3.2 Fluxos Alternativos

Este caso de uso não possui fluxos alternativos.

## 4. Pontos de Extensão

* [UC 01 :  Registrar Histórico] (https://github.com/ComposiTeam/gradPlanner/wiki/UC--01-:-Registrar-Hist%C3%B3rico)

## 5. Protótipo de Interface

Os protótipos serão modelados em iterações futuras.