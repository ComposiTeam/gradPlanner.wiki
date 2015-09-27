##Introdução

Após seguir o guia de como instalar o Docker, iremos virtualizar o mysql que será utilizado no proejto.

##Pré-condições

Docker se baseia no conceito de imagens e container. Imagens são como receitas para a criação de containers.

Os containers são os ambientes computacionais que estão rodando na máquina do usuário. 

O projeto irá utilizar o banco de dados Mysql, por isso o primeiro passo é baixar a imagens do 

Mysql do repositório do DockerHub. Para isso deve ser utilizado o seguinte comando:

sudo docker pull mysql

## Configuração
Altere o seu arquivo hosts e inclua a linha:
11.2.1 gradplannerBD

Baixe o projeto businessModel
Navegue para a pasta: resources

Execute o script createdb.sh como root.

