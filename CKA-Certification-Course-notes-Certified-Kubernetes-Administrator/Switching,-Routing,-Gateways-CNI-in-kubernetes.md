Switching and Routing

Switching 

ip link

ip addr add 192.168.1.10/24 dev eth0

for the second device

ip link

ip addr add 192.168.1.11/24 dev eth0

and confirm by using the ping command 192.168.1.11

routing

default gateway

DNS

dns configurations on linux

coreDNS introduction

network namespaces

docker networking

USEFUL commands

route

ip route add 192.168.2.0/24 via 192.168.1.1

route

You have to configure the route on all the systems

ip link

ip addr

ip addr add 192.168.1.10/24 dev eth0

ip route or route

ip route add 192.168.1.0/24 via 192.168.2.1

instead of pinging the ip of a system you can ping the name but you must make a new entry in the following area

cat >> /etc/hosts

192.168.1.11     <name>

now you can ping <name> and you will get valid ping results

this is known as name resolution

once you have to many names it is a lot easier to just make a dns server and point all hosts to the dns server when trying to resolve a hostname

this way instead of making changes to every host on the network you only have to change the cat >> etc/hosts on the dns server

you can also tell you dns server to forward all unknown hosts to 8.8.8.8 which is googles public nameserver available to everyone, add it by modifying your dns server and add the following line below

Forward ALL to 8.8.8.8

REFERENCES

In the previous lecture we saw why you need a DNS server and how it can help manage name resolution in large environments with many hostnames and Ips and how you can configure your hosts to point to a DNS server. In this article we will see how to configure a host as a DNS server.

We are given a server dedicated as the DNS server, and a set of Ips to configure as entries in the server. There are many DNS server solutions out there, in this lecture we will focus on a particular one – CoreDNS.

So how do you get core dns? CoreDNS binaries can be downloaded from their Github releases page or as a docker image. Let’s go the traditional route. Download the binary using curl or wget. And extract it. You get the coredns executable.


![image](uploads/2ceb337ccd7983216ff49d68193a088e/image.png)
 

Run the executable to start a DNS server. It by default listens on port 53, which is the default port for a DNS server.

Now we haven’t specified the IP to hostname mappings. For that you need to provide some configurations. There are multiple ways to do that. We will look at one. First we put all of the entries into the DNS servers /etc/hosts file.

And then we configure CoreDNS to use that file. CoreDNS loads it’s configuration from a file named Corefile. Here is a simple configuration that instructs CoreDNS to fetch the IP to hostname mappings from the file /etc/hosts. When the DNS server is run, it now picks the Ips and names from the /etc/hosts file on the server.

 
![image](uploads/d981c0d99b907ad0894d55f66c118fc3/image.png)


CoreDNS also supports other ways of configuring DNS entries through plugins. We will look at the plugin that it uses for Kubernetes in a later section.

Read more about CoreDNS here:

https://github.com/kubernetes/dns/blob/master/docs/specification.md

https://coredns.io/plugins/kubernetes/




