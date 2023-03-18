Because this is not a production cluster, nor HA, we will just be using the stock argoCD install.

    kubectl create namespace argocd
    kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml