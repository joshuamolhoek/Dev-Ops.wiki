You can have only one metrics server per cluster

the metrics server is in house memory

how to get started using a metrics server

minikube addons enable metrics-server

git clone https://github.com/kubernetes-incubator/metrics-server.git

kubectl create -f deploy/1.8+/

then you can view the current metrics by using the following commands

kubectl top node

kubectl top pod

Logging

docker un -d kodekloud/event-simulator

docker logs -f ecf

apiVersion: v1
kind: Pod
metadata:
  name: event-simulator-pod
spec:
  containers:
  - name: event-simulator
    image: kodekloud/event-simulator
  - name: image-processor
    image: some-image-processor

Logging commands

kubectl logs webapp-1