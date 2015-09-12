| Versão| Data| Descrição| Ator|
|-------|---------|-----------------------------------------|------------|
|_0.1_|07/09|Estrutura do documento|Tainara|
|_0.2_|10/09|Levantamento dos requisitos não funcionais prioritários|Tainara|
|_0.3_|11/09|Finalização do documento|Tainara
|_1.0_|13/09|Revisão do documento| Gustavo|

### 1. Introdução
	
Este documento lista os requisitos que não foram especificados no modelo de caso de uso. Visa oferecer uma visão mais completa de quais são os requisitos não funcionais do projeto. 


### 2. Visão Geral

Serão expostos os requisitos distribuídos em funcionalidade, usabilidade, confiabilidade, desempenho, suportabilidade, interface e padrões aplicáveis.

***

## 3. Funcionalidade

Os requisitos funcionais são apresentados, em detalhe, através do documento de [Especificação de Casos de Uso](https://github.com/ComposiTeam/gradPlanner/wiki/Specification-use-cases).

## 4. Usabilidade 

As metas de usabilidade definidas por Preece et al (2013) foram utilizadas como fonte de metas para o GradPlanner.

### Eficácia

O sistema deve permitir que o usuário atinja seus objetivos em cada funcionalidade.

### Segurança

O sistema deve impedir que os dados do usuário sejam acessados por terceiros. 

### Learnability

O sistema deve permitir que o usuário entenda rapidamente como utilizar as funcionalidades do sistema.

### Memorability

O sistema deve permitir que o usuário consiga acessar o sistema diversas vezes com a mesma facilidade da primeira vez.

## 5. Confiabilidade 

O sistema deverá estar disponível pelo menos 99,5% do tempo todos os dias da semana.

### Autorização de acesso

O sistema não deverá permitir acesso não autorizado por parte de entidades externas. Para isso, o sistema contará com uma tecnologia de login no qual, apenas os perfis definidos como autênticos poderão ter acesso ao sistema e as dadas funcionalidades.

### Confiabilidade de dados

As informações disponibilizadas no site deverão ser consistentes inequivocamente com aquelas contidas no banco de dados do sistema.

## 6. Desempenho

O tempo de resposta do site deverá ser o menor possível dadas as tecnologias utilizadas. 

O tempo médio de transação de aproximadamente esperado é de no mínimo 1 segundos, e ao máximo 6 segundos. 

## 7. Suportabilidade

Quanto à suportabilidade o sistema deverá atender os critérios descritos abaixo.

### Manutenibilidade

O software será implementado seguindo o padrão Javadoc de folha de estilo e design que visa facilitar futura manutenção.

### Navegadores 

Os navegadores suportados serão navegadores Internet Explorer, Safari, Opera, Firefox e Google Chrome.

## 8. Interface

O sistema apresentará uma interface agradável de fácil acesso e aderência aos moldes estéticos para típicas aplicações web. Isso a fim de facilitar o desempenho do usuário ao utilizar a solução. Cabe ressaltar que aplicação não terá suporte a plataforma mobile, sendo acessível apenas via browser. 

### Interface de Hardware

O sistema proposto necessita dos requisitos mínimos para funcionar corretamente:

> É necessário que se tenha conexão à internet com velocidades mínimas de download a 200kbps e upload a 100kbps.
> Computadores com processadores Intel© Dual Core© ou superior, CPU 420@ 1.6GHz ou superior;
> Sistemas operacionais suportados: Windows 7/8/8.1;

### Interface de Software

Serão necessários os plugins: Macromedia Flash Player, Java Runtime Environment Standard Edition (Java SE), Adobe Acrobat Reader para os navegadores.

## 9. Padrões Aplicáveis

Quanto aos padrões aplicáveis no sistema, o mesmo deverá atender os critérios descritos abaixo.

### Internacionalização

O software será implementado totalmente em inglês com exceção da interação com o usuário que será totalmente em português brasileiro visto que o site é restrito ao público que se comunica nesta linguagem.

### Metodologia

Será utilizada a metodologia UML a modelagem do sistema.


## 10. REFERÊNCIAS

PREECE,  J.;  ROGERS,  Y.;  SHARP,  H.Interaction  Design,  beyond  human-computer interaction.2ª ed. Wiley, 2006.

WTHREEX.Artefato:Especificação  Suplementar  (Modelo).  Disponível  em: <http://www.wthreex.com/rup/portugues/webtmpl/templates/req/rup_sspec.htm>. Último acessoem 09 de setembro de 2015.