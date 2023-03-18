Because these are pis, edit the following and add: cgroup_memory=1 cgroup_enable=memory

    sudo nano /boot/cmdline.txt

Edit the following file to set the static ip

    sudo nano /etc/dhcpcd.conf

Set the ip with the following template. 

    interface eth0
    static ip_address=10.1.50.0/24
    static routers=10.1.50.1
    static domain_name_servers=10.1.20.2

Set the hostname of the pis

    sudo hostnamectl set-hostname pi-k8s-0

Update the pis

    sudo apt update && sudo apt upgrade -y

Install dependencies needed

    sudo apt install iscsi -y

Reboot the pis

    sudo reboot

Installing k3s without servicelb or traefik

    curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik --disable servicelb"  sh -s -