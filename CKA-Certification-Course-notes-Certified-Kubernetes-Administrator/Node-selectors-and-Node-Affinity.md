how to see what Nodes each pod falls under

kubectl get pods -o wide

The following commands are the proper way to label Nodes

kubectl label nodes <node-name> <label-key>=<label-value>

kubectl label nodes node-1 size=Large

An example of a file with a Node Selector

apiVersion:
kind: Pod
metadata:
 name: myapp-pod
spec:
  containers:
  - name: data-processor
    image: data-processor

  nodeSelector:
    size: Large

Followed by the command 

kubectl create -f pod-definition.yml

Node affinity example

apiVersion:
kind:

metadata:
 name: myapp-pod
spec:

 containers:
  - name: data-processor
    image: data-processor
 affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:

        - key: size
          operator: Exists

Types of Node Affinity

requiredDuringSchedulingIgnoredDuringExecution

use where the placement of the pod is crucial

preferredDuringSchedulingIgnoredDuringExecution

use if you want to place on any matching node or any available node

2 other options are as follows

requiredDuringSchedulingRequiredDuringExecution

And

preferredDuringSchedulingRequiredDuringExecution



