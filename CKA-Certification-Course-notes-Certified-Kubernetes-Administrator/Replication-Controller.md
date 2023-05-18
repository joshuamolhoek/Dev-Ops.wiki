in the rc-definition.yml using vi or vim modify it as so

apiVersion: v1
kind: ReplicationController
metadata:
  name: myapp-rc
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
         image: nginx

  replicas: 3

after you save the file exit the file and run the commands to make sure everything is working properly

kubectl create -f rc-definition.yml

kubectl get replicationcontroller

kubectl get pods

you should see the everything is running and you have 3 desired and 3 current and 3 ready pods


replicaset-definition.yml

apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicaset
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
        image: nginx

  replicas: 3
  selector:
     matchLabels:
        type: front-end


after you save and exit the vi/vim of replicaset-definition.yml you just created

run the command

kubectl get replicaset 

followed by

kubectl get pods

and ensure that everything is running properly

How to replace replicas in your pod/app

kubectl replace -f replicaset-definition.yml

kubectl scale --replicas=6 -f replicaset-definition.yml

kubectl scale --replicas=6 replicaset myapp-replicaset


kubectl explain replicaset | grep VERSION

kubectl create -f /root/replicaset-definition-1.yaml

kubectl edit replicaset

You can also use the following command to get all the information regarding your app

kubectl get all



