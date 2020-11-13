# Executar o Amadeus
O objetivo deste artigo é ensinar como fazer para executar o Amadeus em um computador, utilizando o código do projeto disponível no Github e o Docker Compose para executar o Amadeus no computador.
Antes de ir para o passo a passo de execução do Amadeus, primeiro precisamos verificar se o Docker Compose já está instalado no seu computador e caso ainda não esteja instalado, é necessário instalar ele.
## Docker Compose no MacOs
No MacOs o pacote do Docker Compose é instalado junto do aplicativo do Docker, assim é necessário verificar se o Docker está instalado em seu computador, caso não esteja, você pode seguir o tutorial disponibilizado no próprio site do Docker para instalá-lo.
O tutorial de instalação do Docker no MacOs está disponível neste link https://docs.docker.com/docker-for-mac/install/, esta instalação é bem simples, é o mesmo processo utilizado para instalar qualquer um outro aplicativo no MacOS.
Caso prefira, [nesse vídeo](https://youtu.be/ktNYPv6kfVk) do canal Meu Lado Digital do youtube mostrando todo o processo de instalação do Docker no MacOS.

Ao final deste processo, o Docker Compose também vai está instalado em seu computador. Para verificar se o docker e o docker compose estão instalados em seu computador, você pode abrir o aplicativo do Terminal e executar os comandos abaixo.
Para verificar se o Docker está instalado, utilize o seguinte comando:

```shell
docker --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
Docker version 19.03.13, build 4484c469d
```
Para verificar se o Docker Compose está instalado, utilize o seguinte comando:
```shell
docker-compose --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
docker-compose version 1.27.4, build 40524192
```
Caso esses dois comando mostrem a saída com a versão, quer dizer que eles estão instalados em seu computador
## Docker Compose no Linux
No Linux o pacote do Docker Compose é instalado separadamente do aplicativo do Docker, mas como ele depende do Docker para executar, é necessário instalar o Docker e depois instalar o Docker Compose, assim caso o Docker ainda não esteja instalado em seu computador, você pode seguir o tutorial disponibilizado no próprio site do Docker para instalá-lo.
O tutorial de instalação do Docker no Linux está disponível neste link https://docs.docker.com/engine/install/ubuntu/, esta instalação é um pouco complexa, pois é necessário executar vários comandos no terminal para conseguir instala-lo.
Caso prefira, [nesse vídeo](https://youtu.be/gu3cD0jdqG0) do canal AlgaWorks do youtube mostrando todo o processo de instalação do Docker no Ubuntu.

Quando finalizado o processo de instalação do Docker, você também pode utilizar este tutorial https://docs.docker.com/engine/install/linux-postinstall/, para conseguir executar o Docker sem a necessidade de adicionar o sudo antes do comando do Docker.
Depois desses dois passos, agora você pode fazer a instalação do Docker Compose, para isso, siga este tutorial https://docs.docker.com/compose/install/, nele tem as opções de onde você quer instalar o Docker Compose, selecione Linux e execute todos os comandos listados lá para conseguir instalar o Docker Compose no Linux.
Ao final deste processo, o Docker e o Docker Compose vão está instalados em seu computador. Para verificar se o docker e o docker compose estão instalados em seu computador, você pode abrir o terminal do Linux e executar os comandos abaixo.
Para verificar se o Docker está instalado, utilize o seguinte comando:
```shell
docker --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
Docker version 19.03.13, build 4484c469d
```
Para verificar se o Docker Compose está instalado, utilize o seguinte comando:
```shell
docker-compose --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
docker-compose version 1.27.4, build 40524192
```
Caso esses dois comando mostrem a saída com a versão, quer dizer que eles estão instalados em seu computador
## Docker Compose no Windows
No Windows o pacote do Docker Compose é instalado junto do aplicativo do Docker, assim é necessário verificar se o Docker está instalado em seu computador, caso não esteja, você pode seguir o tutorial disponibilizado no próprio site do Docker para instalá-lo.
Caso você esteja utilizando uma versão do Windows 10 Pro, você deve utilizar este tutorial de instalação https://docs.docker.com/docker-for-windows/install/ ou caso o seu Windows seja a versão do Windows 10 Home, você deve utilizar este tutorial https://docs.docker.com/docker-for-windows/install-windows-home/.
Ao final deste processo, o Docker Compose também vai está instalado em seu computador. Para verificar se o docker e o docker compose estão instalados em seu computador, você pode abrir o PowerShell e executar os comandos abaixo.
Para verificar se o Docker está instalado, utilize o seguinte comando:
```shell
docker --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
Docker version 19.03.13, build 4484c469d
```
Para verificar se o Docker Compose está instalado, utilize o seguinte comando:
```shell
docker-compose --version
```
Este comando deve mostrar uma saída parecida com esta:
```shell
docker-compose version 1.27.4, build 40524192
```
Caso esses dois comando mostrem a saída com a versão, quer dizer que eles estão instalados em seu computador