how to set up labels

apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
      app: App1
      function: Front-end



spec:
  containers:
  - name: simple-webapp
    image: simple-webapp
    ports:
      - containerPort: 8080


How to select the pod

kubectl get pods --selector app=App1


how to use in a ReplicaSet

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
  labels:
    app: App1
    function: Front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      app: App1
    template:
      metadata:
        labels:
          app: App1
          function: Front-end
      spec:
        containers:
        - name: simple-webapp
          image: simple-webapp

apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: App1
  ports:
  - protocol: TCP
    port: 80
    targetPort: 9376

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
  labels:
    app: App1
    function: Front-end
  annotations:
      buildversion: 1.34
spec:
  replicas: 3
  selector:
    matchLabels:
      app: App1
  template:
    metadata:
      labels:
        app: App1
        function: Front-end
    spec:
      containers:
      - name: simple-webapp
        image: simple-webapp

How to see all the pods in a select environment

kubectl get pods --selector env=dev --no-headers | wc -l 
    
Another example

kubectl get pods --selector bu=finance --no-headers | wc -l

An example of getting all the pods in an environment

kubectl get all --selector env=prod --no-headers | wc -l

How to identify a pod that is part of multiple environments

kubectl get all --selector env=prod,bu=finance,tier=frontend

If you make changes to a file make sure that you run the following command to apply it

kubectl apply -f replicaset-definition-1.yaml

How to apply a label color to a node

kubectl label node node01 color=blue

how to see all labels on a node

kubeclt describe node node01

How to create a new deployment with a specific name and image with replicas

kubectl create deployment blue --image=nginx --replicas=3

use the following commands to check taints on nodes

kubectl describe node controlplane | grep -i taints

kubectl describe node node01 | grep -i taints









