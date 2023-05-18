kubectl get pods

kubectl get pods --namespace=kube-system

how to create a namespace file, start by running the following command

kubectl create -f namespace-dev.yml

or

kubectl create namespace dev

depending on which directory you are in you will have to use a different command

for dev

kubectl get pods --namespace=dev

for default

kubectl get pods

for prod

kubectl get pods --namespace=prod

you can set which mode you want to be in by typing the following command

kubectl config set-context $(kubectl config current-context) --namespace=dev

then you will be able to type it from the default directory

kubectl get pod

kubectl get pods --namespace=default

kubectl get pods --namespace=prod

kubectl config set-context $(kubectl config current-context) --namespace=prod

kubectl get pods --namespace=dev

kubectl get pods --namespace=default

kubectl get pods

or you can use the following command to name all the namespaces in all pods

kubectl get pods --all--namespaces

you should always create a Resource quota look below at the example

first create it by using the following command

kubectl create -f compute-quota.yaml

apiVersion: v1
kind: ResourceQuota
metadata:
    name: compute-quota
    namespace: dev

spec:
  hard:
    pods: "10"
    requests.cpu: "4"
    requests.memory: 5Gi
    limits.cpu: "10"
    limits.memory: 10Gi

How to find out how many pods are in a namespace use the following command

kubectl -n research get pods --no-headers | wc -l

How to create a new pod in a namespace

kubectl run redis --image=redis -n finance

How to find a specific variable in a namespace

kubectl get pods --all-namespaces | grep blue

kubectl get pods -n=marketing

kubectl get svc -n=marketing
















