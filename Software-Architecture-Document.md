# Histórico de Revisão

|Versão|Data|Descrição|Autor|
|:----:|:--:|:-------:|:---:|
|0.1|16/09/2015|Criação do Documento|Gustavo Coelho|
|0.2|20/09/205|Visão Lógica da Arquitetura|Felipe Sampaio|
|1.0|25/09/2015|Modelagem do Diagrama de Pacotes|Felipe Sampaio, Tainara Reis|
|1.1|27/09/2015|Elaboração do documento|Felipe Sampaio|

# 1 Introdução

O Documento de Arquitetura descreve as principais visões e camadas que abrangem o sistema.

## Finalidade

O Documento de Arquitetura fornece uma visão arquitetural abrangente do sistema, de forma que represente as diversas visões do sistema sem diferentes camadas. O objetivo desse documento é capturar e comunicar as decisões arquiteturais significativas que foram tomadas em relação ao sistema.

## Escopo

Este Documento de Arquitetura de Software se aplica ao Projeto GradPlanner e aos webServices relacionados à ele, desenvolvido na disciplinaa de Desenho de Software da Universidade de Brasília pelo curso de Engenharia de Software.

# Definições, Acrônimos e Abreviações

As definições, acrônimos e abreviações encontram-se vide documento [Glossário.](https://github.com/ComposiTeam/gradPlanner/wiki/Glossary).

# Representação da Arquitetura 

Durante a fase de Elaboração desse projeto, foi planejado elaborar esse documento, de forma a documentar a visão lógica do projeto. As demais visões serão adicionadas ainda nesta fase em iterações futuras.

## Visão Lógica

O Sistema é composto pelas camadas:

* GUI (View)- Interface Gráfica com o Usuário
* Domínio
* Controladores
* Serviços
* DAO
* WebService


Cada camada possui sua responsabilidade, sendo todas separadas de acordo com sua área de interesse. As camadas superiores procuram ser mais específicas em detrimento das demais, e a relação entre as camadas ocorre de forma que a colaboração e o acoplamento entre camadas superiores e inferiores é evitado.

A arquitetura lógica do sistema é especificado de acordo com a figura abaixo:




