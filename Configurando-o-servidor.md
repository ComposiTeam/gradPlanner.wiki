##Introdução

Após seguir o guia de como instalar o Docker, iremos virtualizar o servidor que será utilizado no proejto.

##Pré-condições

Docker se baseia no conceito de imagens e container. Imagens são como receitas para a criação de containers.

Os containers são os ambientes computacionais que estão rodando na máquina do usuário. 

O projeto irá utilizar servidor Jboss, por isso o primeiro passo é baixar a imagens do Jboss do repositório do DockerHub. Para isso deve ser utilizado o seguinte comando:

sudo docker pull jboss/wildfly

## Configuração
A automação do ambiente de desenvolvimento é uma premissa para facilitar o desenvolvimento do projeto. Pensando nisso, foi desenvolvido um script para automatizar a virtualização do banco de dados. Esse script precisa apenas de uma configuração. 

Altere o seu arquivo hosts e inclua a linha: (Obs: o arquivo hosts se encontra no caminho /etc/hosts)
11.2.1 gradplannerBD

## Executando

Baixe o projeto businessModel

Navegue para a pasta: resources

Execute o script createdb.sh como root.

Esse script irá gerar um container com a versão do Mysql necessária para o projeto e criar o banco de dados.

## Observações

1. O script foi testado apenas na distribuição Linux Ubuntu versão 14.04

2. O script cria o bando de dados mas não as tabelas que serão geradas pelo código da aplicação.