# RancherOS


# Requisitos

- Baixar a instalar a última versão do VirtualBox (https://www.virtualbox.org/)
- Baixar a última versão do RancherOS.iso (https://github.com/rancher/os/releases/)
- Baixar os binários do putty.exe e puttygen.exe, se estiver usando Windows (https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

# Configuração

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
