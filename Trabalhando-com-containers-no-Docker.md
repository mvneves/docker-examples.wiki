
## Introdução

O Docker é um sistema que torna simples e fácil executar processos de aplicação em um container, que é como uma máquina virtual, mas mais portátil, mais amigável, e mais dependente do sistema operacional do host. Para uma introdução detalhada aos diferentes componentes do container Docker, confira [The Docker Ecosystem: An Introduction to Common Components](https://www.digitalocean.com/community/tutorials/the-docker-ecosystem-an-introduction-to-common-components).

Nessa tarefa você fará o passo a passo para começar a utilizar container com Docker.

## Passo 0 - Preparação do ambiente de teste (Opcional)

Essa atividade pode ser realizada tanto em uma máquina local Linux (ex: laboratório labredes) quanto em uma máquina virtual na nuvem. Caso seja utilizada uma máquina local, pular para o passo 1.

Caso você opte poter realizar a atividade em uma máquina virtual na nuvem, é possível utilizar um ambiente no serviço AWS Cloud9 ou criar uma máquina virtual manualmente. Caso opte por utilizar AWS Cloud9, o Docker já estará pré-instalado e configurado e você pode pular para o passo 3.

Criar uma máquina virtual na AWS usando uma imagem de Ubuntu server 18.04 LTS:

1. Acessar a console do AWS;
2. Escolher a região us-east-1 (N. Virginia);
3. Entrar na opção EC2 na lista de serviços e iniciar o wizard através do botão "Launch Instance";
4. Escolher o sistema operacional Ubuntu Server 18.04 LTS e tipo t2.micro (Free-tier eligible);
5. Baixar chave de acesso (criar uma nova com o seu nome) e conectar via SSH na instância criada; Voltar até a lista de instâncias e localizar a instância recém criada (dica: colocar um nome para instância); Clicar no botão "Connect" para ler as instruções para conectar-se via SSH;
8. Testar o acesso a instância criada através via SSH.


## Passo 1 - Instalando o Docker

Apagando instalações antigas:

<pre>
sudo apt-get remove docker docker-engine docker.io
</pre>

Instalando o Docker:

<pre>
sudo apt-get update
sudo apt-get install docker.io
</pre>

## Passo 2 - Executando o comando Docker sem sudo

Por padrão, executar o comando docker requer privilégios de root - isto é, você tem de prefixar o comando com sudo. Se você quiser evitar a necessidade de digitar sudo sempre que você executar o comando docker, adicione o seu usuário ao grupo docker:

<pre>
sudo usermod -aG docker $(whoami)
</pre>

Você precisará deslogar e logar novamente com o mesmo usuário para habilitar essa alteração.

Utilzie o comando `groups` para verificar se o procedimento funcionou, por exemplo:
<pre>
groups
ubuntu adm dialout cdrom floppy sudo audio dip video plugdev lxd netdev docker
</pre>

Repare o usuário agora faz parte do grupo `docker`. O restante desse roteiro assume que você está executando o comando docker como um usuário do grupo docker. Se você escolher não fazer dessa forma, por favor prefixe os comandos com sudo.

## Passo 3 - Utilizando o comando docker

Com o docker instalado e funcionando, agora é hora de começar a familiarizar-se com o utilitário de linha de comando. Utilizar o docker consiste em passar a ele uma cadeia de opções seguida de argumentos. Para ver todos os subcomandos disponíveis, digite:

<pre>
docker
</pre>

A lista completa de subcomandos disponíveis inclui:

<pre>
Usage:	docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

...

Commands:
  attach      Attach local standard input, output, and error streams to a running container
  build       Build an image from a Dockerfile
  commit      Create a new image from a container's changes
  cp          Copy files/folders between a container and the local filesystem
  create      Create a new container
  diff        Inspect changes to files or directories on a container's filesystem
  events      Get real time events from the server
  exec        Run a command in a running container
  export      Export a container's filesystem as a tar archive
  history     Show the history of an image
  images      List images
  import      Import the contents from a tarball to create a filesystem image
  info        Display system-wide information
  inspect     Return low-level information on Docker objects
  kill        Kill one or more running containers
  load        Load an image from a tar archive or STDIN
  login       Log in to a Docker registry
  logout      Log out from a Docker registry
  logs        Fetch the logs of a container
  pause       Pause all processes within one or more containers
  port        List port mappings or a specific mapping for the container
  ps          List containers
  pull        Pull an image or a repository from a registry
  push        Push an image or a repository to a registry
  rename      Rename a container
  restart     Restart one or more containers
  rm          Remove one or more containers
  rmi         Remove one or more images
  run         Run a command in a new container
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  search      Search the Docker Hub for images
  start       Start one or more stopped containers
  stats       Display a live stream of container(s) resource usage statistics
  stop        Stop one or more running containers
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE
  top         Display the running processes of a container
  unpause     Unpause all processes within one or more containers
  update      Update configuration of one or more containers
  version     Show the Docker version information
  wait        Block until one or more containers stop, then print their exit codes

Run 'docker COMMAND --help' for more information on a command.
</pre>

Para ver informações globais de sistema sobre o Docker, utilize:

<pre>
docker info
</pre>

## Passo 4 - Trabalhando com imagens do docker

Os containeres Docker são executados a partir de imagens Docker. Por padrão, ele puxa essas imagens do Docker Hub, um cadastro de imagens gerenciado pela empresa por trás do projeto Docker. Qualquer um pode construir e hospedar imagens Docker no Docker Hub, assim muitas aplicações e distribuições Linux que você vai precisar para rodar o Docker tem imagens que são mantidas no Docker hub.

Para validar a instalação e verificar se você pode acessar e baixar imagens a partir do Docker hub, digite:

<pre>
docker run hello-world
</pre>

A saída, que deve incluir o que se segue, deve indicar que o Docker está executando corretamente:

<pre>
...
Hello from Docker.
This message shows that your installation appears to be working correctly.
...
</pre>

Você pode criar a própria imagem ou procurar por imagens disponíveis no Docker Hub utilizando o comando docker com o subcomando search. Por exemplo, para procurar por uma imagem Ubuntu, digite:

<pre>
docker search ubuntu
</pre>

O script vai rastrear o Docker Hub e retornar uma listagem de todas as imagens cujo nome corresponde à string de pesquisa. Nesse caso, a saída será semelhante à seguinte:

<pre>
NAME                              DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
ubuntu                            Ubuntu is a Debian-based Linux operating s...   3808      [OK]       
ubuntu-upstart                    Upstart is an event-based replacement for ...   61        [OK]       
torusware/speedus-ubuntu          Always updated official Ubuntu docker imag...   25                   [OK]
rastasheep/ubuntu-sshd            Dockerized SSH service, built on top of of...   24                   [OK]
ubuntu-debootstrap                debootstrap --variant=minbase --components...   23        [OK]       
nickistre/ubuntu-lamp             LAMP server on Ubuntu                           6                    [OK]
nickistre/ubuntu-lamp-wordpress   LAMP on Ubuntu with wp-cli installed            5                    [OK]
nuagebec/ubuntu                   Simple always updated Ubuntu docker images...   4                    [OK]
nimmis/ubuntu                     This is a docker images different LTS vers...   4                    [OK]
maxexcloo/ubuntu                  Docker base image built on Ubuntu with Sup...   2                    [OK]
admiringworm/ubuntu               Base ubuntu images based on the official u...   1                    [OK]

...
</pre>

Na coluna OFFICIAL, OK indica uma imagem construída e suportada pela empresa por trás do projeto. Uma vez que você tenha identificado a imagem que você gostaria de usar, você pode baixá-la para seu computador utilizando o subcomando pull, dessa forma:

<pre>
docker pull ubuntu
</pre>

Depois de uma imagem ter sido baixada, você pode então executar um container usando a imagem com o subcomando run. Se uma imagem não tiver sido baixada quando o docker é executado com o subcomando run, o cliente Docker irá primeiro baixar a imagem, depois executar um container utilizando-a:

<pre>
docker run ubuntu
</pre>

Para ver as imagens que foram baixadas em seu computador, digite:

<pre>
docker images
</pre>

A saída deve se parecer com algo assim:

<pre>
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              latest              1d622ef86b13        2 weeks ago         73.9MB
hello-world         latest              bf756fb1ae65        4 months ago        13.3kB
</pre>

## Passo 5 — Executando um container Docker

O container hello-world que você executou previamente é um exemplo de container que executa e sai, depois de emitir uma mensagem de teste. Os containeres, contudo, podem ser muito mais úteis do que isso, e eles podem ser interativos. Afinal, eles são semelhantes às maquinas virtuais, apenas com recursos mais leves e amigáveis.

Como um exemplo, vamos executar um container utilizando a última imagem do Ubuntu. A combinação das opções -i e -t fornece a você acesso ao shell interativo dentro do container:

<pre>
docker run -it ubuntu
</pre>

Seu prompt de comando deve mudar para refletir o fato de que você está agora trabalhando dentro do container e deve assumir essa forma:

<pre>
root@900c4ceef905:/#
</pre>

Importante: Observe o id do container no prompt de comando. Nesse exemplo, ele é 900c4ceef905.

Agora você pode executar qualquer comando dentro do container. Por exemplo, vamos atualizar o banco de dados de pacotes dentro do container. Repare que você já está executando com usuário root:

<pre>
apt-get update
</pre>

A seguir instale qualquer aplicação nele. Vamos instalar o interpretador do python, por exemplo.

<pre>
apt-get install python3
</pre>

## Passo 6 - Salvando alterações em um container para uma imagem Docker

Quando você inicia uma imagem Docker, você pode criar, modificar, e deletar arquivos da mesma forma que você faz em uma máquina virtual. As alterações que você realiza somente serão aplicadas àquele container. Você pode iniciá-lo e pará-lo, mas uma vez que você o destrói com o comando docker rm, as alterações serão perdidas para sempre.

Essa seção mostra como salvar o estado de um container como uma nova imagem Docker.

Após a instalação do python dentro do container Ubuntu, você tem agora um container executando uma imagem, mas o container é diferente da imagem que você utilizou para criá-lo.

Para salvar o estado do container como uma nova imagem, primeiro saia dele:

<pre>
exit
</pre>

Depois, commite as alterações para uma nova instância de imagem Docker utilizando o seguinte comando. O ID do container é o que você anotou anteriormente no roteiro quando você iniciou a sessão interativa de docker. Você também pode obter o ID do container através do comando `docker ps -a`.

docker commit -m "O que você fez na imagem" -a "Nome do Autor" id-do-container nome-da-nova-imagem

Por exemplo:

<pre>
docker commit -m "Instala python" -a "Marcelo Neves" 900c4ceef905 ubuntu-python
</pre>

Nota: Quando você faz commit de uma imagem, a nova imagem é salva localmente, isto é, no seu computador. Posteriormente nesse roteiro, você irá aprender como carregar uma imagem para um repositprio remoto como o Docker Hub, de forma que ela possa ser acessada e utilizada por você e por outras pessoas.

Após a conclusão dessa operação, a listagem de imagens Docker no seu computador agora deve mostrar a nova imagem, bem como a antiga de onde ela se derivou:

<pre>
docker images
</pre>

A saída deve ser semelhante a essa:

<pre>
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu-python       latest              900c4ceef905        5 seconds ago       127.8 MB
ubuntu              latest              1d622ef86b13        2 weeks ago         73.9MB
hello-world         latest              bf756fb1ae65        4 months ago        13.3kB
</pre>

No exemplo acima, ubuntu-python é a nova imagem, que foi derivada da imagem ubuntu existente no Docker Hub. A diferença no tamanho reflete as alterações que foram realizadas. E nesse exemplo, a alteração foi que o python foi instalado. Assim, da próxima vez que você precisar executar um container utilizando Ubuntu com python pré-instalado, você pode simplesmente utilizar a nova imagem. Imagens podem também ser construídas a partir do que é chamado Dockerfile, que será abordado no passo 9.


## Passo 7 - Listando e gerenciando containeres Docker

Após a utilização do Docker por um tempo, você terá muitos containeres ativos (executando) e inativos em seu computador. Para visualizar os ativos, utilize:

<pre>
docker ps
</pre>

Você verá uma saída semelhante à seguinte:

<pre>
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
f7c79cc556dd        ubuntu              "/bin/bash"         3 hours ago         Up 3 hours                              silly_spence
</pre>

Para ver todos os containeres - ativos e inativos, passe ao comando a opção -a:

<pre>
docker ps -a
</pre>

Para ver o último container que você criou, passe ao comando a opção -l:

<pre>
docker ps -l
</pre>

Para parar um container ativo, utilize o comando stop:

<pre>
docker stop id-do-container
</pre>

Para iniciar novamente um container inativo, utilize o comando start:

<pre>
docker start id-do-container
</pre>

Para acessar o terminal de um container em execução, utilize o seguinte comando:

<pre>
docker attach id-do-container
</pre>

## Passo 8 - Carregando imagens Docker para um repositório remoto

O próximo passo lógico depois da criação de uma nova imagem a partir de uma imagem existente é compartilhá-la com alguns de seus colegas, com o mundo inteiro no Docker Hub, ou com outro registro Docker que você tenha acesso. Para carregar uma imagem para o Docker Hub ou qualquer outro registro Docker, você deve possuir uma conta lá.

Para criar uma conta no [Docker Hub](https://hub.docker.com/), registre-se no Docker Hub. Posteriormente, para carregar a sua imagem, primeiro faça o login no Docker Hub. Você será solicitado a se autenticar:

<pre>
docker login -u username-do-registro-docker
</pre>

Se você especificou sua senha corretamente, a autenticação será realizada com sucesso com uma saída similar a seguir.

<pre>
$ docker login -u mvneves
Password: 
WARNING! Your password will be stored unencrypted in /home/ubuntu/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
</pre>

**IMPORTATE:** sua senha ficará salva de forma desprotegida no arquivo ~/.docker/config.json. Remova esse arquivo quando concluir o experimento: rm ~/.docker/config.json

Então, você poderá carregar sua própria imagem para o repositório remoto utilizando:

<pre>
docker tag id-da-imagem-local username-do-registro-docker/nome-da-imagem-docker
docker push username-do-registro-docker/nome-da-imagem-docker
</pre>

Levará algum tempo para completar, e quando estiver completo, a saída será semelhante à seguinte:

<pre>
$ docker tag 900c4ceef905 mvneves/ubuntu-python
$ docker push mvneves/ubuntu-python
The push refers to repository [docker.io/mvneves/ubuntu-python]
21f199382924: Pushed 
8891751e0a17: Mounted from library/ubuntu 
2a19bd70fcd4: Mounted from library/ubuntu 
9e53fd489559: Mounted from library/ubuntu 
7789f1a3d4e9: Mounted from library/ubuntu 
latest: digest: sha256:b1d649932e60dd368e77a201d8b281b7a0a468ab814aff96d0ccdabee0954e39 size: 1364
</pre>

Após carregar uma imagem para um registro, ela deve ser listada no painel de sua conta, como no exemplo abaixo:

* https://hub.docker.com/r/mvneves

## Passo 9 - Criando um container usando Dockerfile

Por fim, essa seção demonstra como criar uma imagem docker a partir de um arquivo Dockerfile. Esse tipo de arquivo descreve como a imagem será criada e quais comandos serão executados no container.

O exemplo a seguir criar um container para hospedar um servidor Web estático.

Criar um arquivo HTML simples contendo o seu nome, por exemplo:

`
echo "<h1>Marcelo Neves</h1>" > index.html
`

Criar um arquivo chamado `Dockerfile` com as regras para criação do container:

<pre>
# Especifica a imagem de origem
FROM ubuntu

# Instala os pacotes
RUN apt-get update
RUN DEBIAN_FRONTEND="noninteractive" apt-get -y install tzdata 
RUN apt-get install -y \
    apache2 \
 && rm -rf /var/lib/apt/lists/*

# Copia o arquivo html
COPY ./index.html /var/www/html/
 
# Expõe a porta do apache
EXPOSE 80
 
# Executa o apache
CMD ["/usr/sbin/apache2ctl", "-DFOREGROUND"]
</pre>

Criar uma imagem:

<pre>
docker build -t webserver .
</pre>

Visualizar imagem criada:
<pre>
docker images
</pre>

Executar o container:

<pre>
docker run -t -d -p 8080:80 --name myserver webserver
</pre>

Para testar, acesse o endereço IP público da máquina virtual através do seu browser, caso esteja utilizando o ambiente AWS. Se estiver executando o container localmente, acessar diretamente o endereço http://localhost:8080. Ou pelo terminal da seguinte forma: 

<pre>
curl http://localhost:8080
</pre>

Para o container:
<pre>
docker stop myserver
</pre>

## Referências

* Como Instalar e Usar o Docker no Ubuntu 16.04: https://www.digitalocean.com/community/tutorials/como-instalar-e-usar-o-docker-no-ubuntu-16-04-pt

