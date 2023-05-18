Common use of a taint - to prevent any nodes or pods to be assigned to the master node or a specific node that you designate 

kubectl taint nodes node-name key=value:taint-effect

kubectl taint nodes node1

apiVersion:
kind: Pod
metadata:
 name: myapp-pod
spec:
  containers:
  - name: nginx-container
    image: nginx
  tolerations:
  - key:"app"
    operator: "Equal"
    value: "blue"
    effect:"NoSchedule"


How to see if a taint

kubectl describe node kubemaster | grep Taint

How to apply a taint to a specific node

kubectl taint nodes node01 spray=mortein:NoSchedule

after using vi to create/modify a file run the following command to ensure that it is created properly

kubectl create -f mosquito.yaml

then verify that the file you just created is running using the following command

kubectl get pods

How to remove a Taint from a node

kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-





