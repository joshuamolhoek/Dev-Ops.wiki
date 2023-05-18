an example of adding ingress to a file

policyTypes:

- Ingress

ingress:

- from:

  - podSelector:

      matchLabels:
  
        name: api-pod

  ports:
  - protocol: TCP

  port: 3306


apiVersion: netorking.k8s.io/v1

kind: NetowrkPolicy

metadata:

  name: db-policy

spec:

  podSelector:

    matchLabels:

      role: db

   policyTypes:

   - Ingress

   ingress:

   - from:

     - podSelector:

         matchLabels:

           name: api-pod

      ports:
  
      - protocol: TCP

        port: 3306

followed by this command to create the policy

kubectl create -f policy-definition.yaml

Note

Solutions that support Network Policies:

Kube-router, Calico, Romana, Weave-net

Solutions that DO NOT Support Network Policies:

Flannel



developing Network Policies

apiVersion: networking.k8s.io/v1

kind: NetworkPolicy

metadata:

  name: db-policy

spec:

  podSelector:

    matchLabels:

      role: db

  policyTypes:

  - Ingress

  - Egress

  ingress:
  
  - from:

    - podSelector:
   
          matchLabels:

            name: api-pod

      namespaceSelector:

          matchLabels:

            name: prod

     - ipBlock:
 
           cidr: 192.168.5.10/32

    ports:

    - protocol: TCP

      port: 3306

  egress:
  
  - to:

    - ipBlock:

          cidr: 192.168.5.10/32

    ports:

    - protocol: TCP

      port: 80

USEFUL COMMANDS

kubectl get networkpolicy

kubectl get netpol

