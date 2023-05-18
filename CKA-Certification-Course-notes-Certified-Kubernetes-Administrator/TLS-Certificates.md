Symmetric Encryption - where the user and the server are using the same key when sending traffic back and forth, it is risky as a hacker can use a sniffer on the network and access the key that you are using to encrypt or decrypt the traffic

Asymmetric Encryption - uses private key and public key, everyone will be able to see your public key but wont be able to unlock the information without your private key, for example you would use the ssh-keygen command that would create 2 files, id_rsa and id_rsa.pub, from this point you would send your public key to the desired server or device and it would not be locked unless it uses your private key to unlock it

file that are encrypted with a public key will look like the examples below

server.crt

server.pem

client.crt

client.pem

files that are encrypted through your private key will look like the examples below

server.key

server-key.pem

client.key

client-key.pem

you can generate a key by using the following command

openssl genrsa -out ca.key 2048

openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr

openssl x509  -req -in ca.csr -signkey ca.key -out ca.crt

when deploying the certificates you can do it manually or by using kube adm

when deploying them manually you will use the following code

cat /etc/systemd/system/kube-apiserver.service

when using kube adm the command will look something like this

cat/etc/kubernetes/manifests/kube-apiserver.yaml


