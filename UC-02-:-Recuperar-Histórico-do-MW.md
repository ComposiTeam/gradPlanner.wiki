### Histórico de Versões

| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|04/09|Identificação do fluxo básico|Tainara|
|_0.2_|06/09|Inserção dos demais tópicos|Tainara|
|_0.3_|13/09|Protótipos|Felipe|
|_1.0_|13/09|Revisão do documento| Tainara|

### 1. Introdução

**Ator Principal:** Aluno 

**Descrição:** Este caso de uso descreve os procedimentos para que o sistema possa obter dados do histórico do aluno a partir do MW.

### 2. Pré-condições


1)	Usuário possui o perfil “Aluno” ;

2)	Operação disponível nos seguintes casos:

    2.1)	O usuário está logado;
    
    2.2)	O sistema MW está disponível;

    2.3)	A matrícula informada pelo aluno deve ser válida bem como a senha do MW.

### 3. Fluxo de Execução

### 3.1 Fluxo Básico

1) O usuário seleciona a opção Registrar Histórico;

2) O usuário seleciona a opção Recuperar Histórico do MW;

3) O usuário informa sua matrícula e senha do MW;

4) O sistema inicia o processo de recuperação;

5) O sistema mantém informado o usuário sobre o andamento do processo;

6) O sistema informa que o processo foi concluído;

7) O sistema exibe os dados recuperados.

8) O caso de uso é encerrado.

### 3.2 Fluxos Alternativos

Nenhum fluxo alternativo é possível neste caso de uso.

#### 4. Pós Condições

* As informações do histórico do aluno estarão disponíveis para utilização na [simulação do IRA](https://github.com/ComposiTeam/gradPlanner/wiki/UC-03-:-Simular-IRA)

### 5. Protótipo de Interface

### 5.2 Protótipo Fluxo Básico
![](https://github.com/ComposiTeam/Imagens/blob/master/UseCase_Specifications/recuperar_historico.png)