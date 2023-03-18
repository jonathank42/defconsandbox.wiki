Installing k3s without servicelb or traefik

     curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik --disable servicelb"  sh -s -
