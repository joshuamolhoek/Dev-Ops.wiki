ETCD – Commands (Optional)
(Optional) Additional information about ETCDCTL UtilityETCDCTL is the CLI tool used to interact with ETCD.ETCDCTL can interact with ETCD Server using 2 API versions – Version 2 and Version 3.  By default it’s set to use Version 2. Each version has different sets of commands.

For example, ETCDCTL version 2 supports the following commands:

etcdctl backup

etcdctl cluster-health

etcdctl mk

etcdctl mkdir

etcdctl set

Whereas the commands are different in version 3

etcdctl snapshot save

etcdctl endpoint health

etcdctl get

etcdctl put

To set the right version of API set the environment variable ETCDCTL_API command

export ETCDCTL_API=3

When the API version is not set, it is assumed to be set to version 2. And version 3 commands listed above don’t work. When API version is set to version 3, version 2 commands listed above don’t work.

Apart from that, you must also specify the path to certificate files so that ETCDCTL can authenticate to the ETCD API Server. The certificate files are available in the etcd-master at the following path. We discuss more about certificates in the security section of this course. So don’t worry if this looks complex:

--cacert /etc/kubernetes/pki/etcd/ca.crt

--cert /etc/kubernetes/pki/etcd/server.crt

--key /etc/kubernetes/pki/etcd/server.key

So for the commands, I showed in the previous video to work you must specify the ETCDCTL API version and path to certificate files. Below is the final form:

kubectl exec etcd-controlplane -n kube-system -- sh -c "ETCDCTL_API=3 etcdctl get / --prefix --keys-only --limit=10 --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt --key /etc/kubernetes/pki/etcd/server.key"




kubectl run nginx --image nginx

kubectl get pods

kubectl describe pod myapp-pod

Creating a pod using vim/vi pod.yaml

apiVersion: v1
kind: Pod
metadata: 
  name: nginx
  labels: 
    app: nginx
    tier: frontend
spec:
  containers: 
  - name: nginx
    image: nginx

after creating run the cat pod.yaml to see the outcome

kubectl apply -f pod.yaml

kubectl get pods

kubectl describe pod nginx (for more information on the pod)

kubectl delete pod nginx

kubectl edit pod podname

kubectl create -f /tmp/kubectl-edit-ccvrq.yaml

kubectl get pod webapp -o yaml > my-new-pod.yaml

vi my-new-pod.yaml

kubectl edit deployment my-deployment

If you want to replace a file you just edited and make sure that it takes properly use the following command

kubectl replace -f elephant.yaml --force









![image](uploads/e8b7d0cbfbeeb9a5619b3f0ff9581b7a/image.png)