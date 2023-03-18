Installing k3s without servicelb or traefik

     curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik --disable servicelb"  sh -s -

Because these are pis, edit the following and add: cgroup_memory=1 cgroup_enable=memory

     sudo nano /boot/cmdline.txt