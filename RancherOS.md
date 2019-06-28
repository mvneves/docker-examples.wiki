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

Criar um arquivo 

#cloud-config


`rancher:`
  `network:`
    `interfaces:`
      `eth0:`
        `address: <YOUR IP ADDRESS>/<SUBNET>`
        `gateway: <YOUR GATEWAY IP>`
        `mtu: 1500`
        `dhcp: false`
    `dns:`
      `nameservers:`
      `- 8.8.8.8`
      `- 8.8.4.4`

`ssh_authorized_keys:`
  `- ssh-rsa <KEY>`
<pre>

