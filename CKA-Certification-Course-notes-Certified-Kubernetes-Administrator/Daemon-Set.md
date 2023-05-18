Example of a Daemon Set in a .yaml file

apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitoring-daemon
spec:
  selector:
     matchLabels:
       app: monitoring-agent
     template:
        metadata:
          labels:
            app: monitoring-agent
        spec:
          containers:
          - name: monitoring-agent
            image: monitoring-agent

use the following command to create the Daemon set

kubectl create -f daemon-set-definition.yaml

to view the daemon set use the following commands

kubectl get daemonsets

kubectl describe daemonsets monitoring-daemon

How to find out how many daemonsets there are in total

kubectl get daemonsets --all-namespaces

kubectl get all --all-namespaces

kubectl describe daemonset kube-proxy --namespace=kube-system

kubectl describe daemonset kube-flannel-ds --namespace=kube-flannel