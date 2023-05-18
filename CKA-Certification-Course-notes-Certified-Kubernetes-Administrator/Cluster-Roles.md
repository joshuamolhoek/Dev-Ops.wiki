Namespace

Namespaced are pods, replicasets, jobs, deployments, services, secrets, roles, rolebindings, configmaps, pvc

kubectl api-resources --namespaced=true

cluster scoped are nodes, pv, clusterroles, clusterrolebindings, certificatesigningrequests, namespaces

kubectl api-resources --namespaced=false

Creating a cluster role

make a file called cluster-admin-role.yaml

apiVersion: rbac.authorization.k8s.io/v1

kind: ClusterRole

metadata:

  name: cluster-administrator

rules:

- apiGroups: [""]

  resources: ["nodes"]

  verbs: ["list", "get", "create", "delete"]

then create it using the following command

kubectl create -f cluster-admin-role.yaml

then create your cluster-admin-role-binding.yaml file

apiVersion: rbac.authorization.k8s.io/v1

kind: ClusterRoleBinding

metadata:

  name: cluster-admin-role-binding

subjects:

- kind: User

  name: cluster-admin

  apiGroup: rbac.authorization.k8s.io

roleRed:

  kind: ClusterRole

  name: cluster-administrator

  apiGroup: rbac.authorization.k8s.io

then create it using the following command

kubectl create -f cluster-admin-role-binding.yaml

USEFUL COMMANDS

kubectl get clusterrolebindings --no-headers | wc -l

kubectl describe clusterrolebinding cluster-admin

the following is an example of a clusterrole made for a user

---

kind: ClusterRole

apiVersion: rbac.authorization.k8s.io/v1

metadata:

  name: storage-admin

rules:

- apiGroups: [""]

  resources: ["persistentvolumes"]

  verbs: ["get", "watch", "list", "create", "delete"]

- apiGroups: ["storage.k8s.io"]

  resources: ["storageclasses"]

  verbs: ["get", "watch", "list", "create", "delete"]

---

kind: ClusterRoleBinding

apiVersion: rbac.authorization.k8s.io/v1

metadata:

  name: michelle-storage-admin

subjects:

- kind: User

  name: michelle

  apiGroup: rbac.authorization.k8s.io

roleRef:

  kind: ClusterRole

  name: storage-admin

  apiGroup: rbac.authorization.k8s.io

followed by the command to create the file

kubectl create -f <file-name>.yaml


