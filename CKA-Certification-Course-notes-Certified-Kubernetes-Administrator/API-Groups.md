USEFUL COMMANDS

curl https://kube-master:6443/version

curl https://kube-master:6443/api/v1/pods


/api is the core groups it includes /v1 and namespaces, events, bindings, configmaps, pods, endpoints, PV, secrets, rc, nodes, pvc, services

/apis is the named groups and includes /apps, /extensions /networking.k8s.io, /storage.k8s.io, /authentication.k8s.io, /certificates.k8s.io

for more information you can look on your cluster or on the kubernetes website

curl http://localhost:6443 -k

curl http://localhost:6443/apis -k | grep "name"

kubectl proxy

curl http://localhostL8001 -k



