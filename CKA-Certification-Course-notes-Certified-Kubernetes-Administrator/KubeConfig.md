curl https://my-kube-playground:6443/api/v1/pods \ 

--key admin.key 

--cert admin.crt

--cacert ca.crt

kubectl get pods

--kubeconfig config

it is a lot easier to create a file and then input the variables into the file for example look below

kubeconfig file

--server my-kube-playground:6443

--client-key admin.key

--client-certificate admin.crt

--certificate-authority ca.crt

the following is what a kubeconfig file will look like in yaml format

apiVersion:v1

kind: Config

current-context: dev-user@google

clusters:

- name: my-kube-playground

- name: development

- name: production

- name: google

contexts:

- name: my-kube-admin@my-kube-playground

- name: dev-user@google

- name: prod-user@production

users:

- name: my-kube-admin

- name: admin

- name: dev-user

- name: prod-user

to view the kube config file use the command

kubectl config view

kubectl config use-context prod-user@production

kubectl config -h

apiVersion: v1

kind: Config

clusters:

- name: production

  cluster:

    certificate-authority-data: <key that you generated>


USEFUL COMMANDS

kubectl config view

kubectl config --kubeconfig=/root/my-kube-config use-context research

kubectl config --kubeconfig=/root/my-kube-config current-context





