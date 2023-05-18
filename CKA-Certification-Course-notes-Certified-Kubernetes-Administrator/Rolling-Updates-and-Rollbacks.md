how to see the status of the deployment

kubectl rollout status deployment/myapp-deployment

kubectl rollout history deployment/myapp-deployment

Example of what set up should look like

apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
      app: myapp
      type: front-end
spec:
  template:
    metadata:
     name: myapp-pod
     labels:
        app: myapp
        type: front-end
     spec:
       containers:
       - name: nginx-container
         image: nginx:1.7.1
replicas: 3
selector:
   matchLabels:
      type: front-end

kubectl apply -f deployment-definition.yml

kubectl set image deployment/myapp-deployment \ nginx=nginx:1.9.1

kubectl get replicasets

how to rollback

kubectl rollout undo deployment/myapp-deployment

confirm the rollback by using the following commands

kubectl get replicasets

kubectl get replicasets

kubectl create -f deployment-definition.yml

kubectl get deployments

kubectl appy -f deployment-definition.yml

kubectl set image deployment/myapp-deployment nginx=nginx:1.9.1

kubectl rollout status deployment/myapp-deployment

kubectl rollout history deployment/myapp-deployment

kubectl rollout undo deployment/myapp-deployment

How to change the current pods deployment using rolling update

kubectl edit deployment frontend

once your in the file that you want change the image to the desired image and save the file