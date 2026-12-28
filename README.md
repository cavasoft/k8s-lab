# Kubernetes lab

My two-node cluster (one control plane, one worker, v1.34), used to practise for the CKA exam.

- `website/`: runs my website on the cluster
- `notes/`: troubleshooting notes

## Run the website
    git clone https://github.com/cavasoft/my-site.git /tmp/my-site
    kubectl apply -f website/namespace.yaml
    kubectl -n web create configmap site --from-file=/tmp/my-site/index.html --from-file=/tmp/my-site/lab.html --from-file=/tmp/my-site/style.css
    kubectl apply -f website/app.yaml
