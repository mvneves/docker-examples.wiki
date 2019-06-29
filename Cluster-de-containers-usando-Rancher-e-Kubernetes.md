# Containers usando Rancher e Kubernetes

Esse tutorial descreve o processo de instalação de configuração de um "cluster" para orquestração de containers. 

# Requisitos

- Baixar a instalar a última versão do VirtualBox (https://www.virtualbox.org/)
- Baixar a imagem rancheros.iso da última versão do RancherOS (https://github.com/rancher/os/releases/)
- Baixar os binários do putty.exe e puttygen.exe, se estiver usando Windows (https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

# RancherOS

Criar uma nova máquina virtual para o RancherOS usando VirtualBox com as seguintes configurações:

- Nome: RancherOS
- Tipo: Linux
- Versão: Linux 64-bit
- Memória: mínimo 1024 MB
- Armazenamento: selecionar rancheros.iso para bootar via CD/DVD
- Rede: Bridged Adapter

Iniciar a VM e acessar a console do RancherOS para descobrir o endereço IP da VM:

```
ifconfig eth0
```

Alterar a senha do usuário rancher:
```
sudo passwd rancher
```

Acessar a VM via SSH (usar putty.exe no Windows):
```
ssh rancher@ip-da-vm
```

Criar um arquivo chamado cloud-config.yml na máquina virtual.

Exemplo de conteúdo do arquivo:

```
rancher:
  network:
    interfaces:
      eth0:
        address: 172.16.1.20/24
        gateway: 172.16.1.1
        mtu: 1500
        dhcp: false
    dns:
      nameservers:
      - 8.8.8.8
      - 8.8.4.4

ssh_authorized_keys:
  - ssh-rsa <KEY>
```

Gerar um par de chaves RSA (usar puttygen.exe no Windows ou ssh-keygen no Linux) e copiar o conteúdo da chave pública para o campo <KEY> do arquivo cloud-config.yml.

Verificar o nome do dispositivo de disco da VM (no exemplo abaixo, é /dev/sda):
```
sudo fdisk -l
Disk /dev/sda: 10 GiB, 10737418240 bytes, 20971520 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

Instalar RancherOS no disco da VM:

```
sudo ros install -c cloud-config.yml -d /dev/sda
```

Exemplo de saída do comando de instalação:

```
[rancher@rancher ~]$ sudo ros install -c cloud-config.yml -d /dev/sda
INFO[0000] No install type specified...defaulting to generic 
Installing from rancher/os:v1.5.2
Continue [y/N]: y
INFO[0004] start !isoinstallerloaded                    
INFO[0004] trying to load /bootiso/rancheros/installer.tar.gz 
f1b5933fe4b5: Loading layer  5.796MB/5.796MB
41293a313af1: Loading layer   17.1MB/17.1MB
e37715e4fba7: Loading layer   5.12kB/5.12kB
52c635d0f117: Loading layer  11.85MB/11.85MB
561a838a8b63: Loading layer  1.645MB/1.645MB
3079d3fb22ab: Loading layer  1.536kB/1.536kB
cefa9b354d90: Loading layer   2.56kB/2.56kB
656bff4d662a: Loading layer   2.56kB/2.56kB
9e5af0ca994b: Loading layer  3.072kB/3.072kB
Loaded image: rancher/os-installer:latest
INFO[0006] Loaded images from /bootiso/rancheros/installer.tar.gz 
INFO[0006] starting installer container for rancher/os-installer:latest (new) 
Installing from rancher/os-installer:latest
mke2fs 1.44.5 (15-Dec-2018)
64-bit filesystem support is not enabled.  The larger fields afforded by this feature enable full-strength checksumming.  Pass -O 64bit to rectify.
Creating filesystem with 2620928 4k blocks and 2621440 inodes
Filesystem UUID: 47346493-43a1-461e-90d6-9861d9bd9a29
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done 

Continue with reboot [y/N]: n
[rancher@rancher ~]$ sudo poweroff
```

Alterar a configuração da VM e remover boot via CD/DVD. A partir de agora a VM deve bootar do próprio disco recem instalado.

Iniciar a VM novamente.

Logar na VM via SSH (dessa vez usando a chave privada criada anteriormente).

Alterar a senha da VM novamente.

## Rancher

## Instalação

Logar na VM via SSH e instalar iniciar um container contando o rancher:

```
sudo docker run -d --restart=unless-stopped -p 8080:8080 rancher/server:stable
```

Na máquina host, abrir um browser para o IP da VM usando a porta 8080 (exemplo: http://ip-da-vm:8080)

### Configuração

Adicionar uma novo nó na infraestrutura, através do menu INFRAESTRUCTURE > Node e escolher a opção Add Node. Seguir as instruções da página. Ao final, copiar a linha de comando para registrar o node.


# Referências

- Simulating a data center with Kubernetes using virtual machines in your computer: https://medium.com/@shalithasuranga/simulating-a-data-center-with-virtual-machines-in-your-computer-76a434c02585
- Configuring RancherOS: https://rancher.com/docs/os/v1.2/en/configuration/
- RancherOS: Installing to hard disk: https://sdbrett.com/BrettsITBlog/2017/01/rancheros-installing-to-hard-disk/
