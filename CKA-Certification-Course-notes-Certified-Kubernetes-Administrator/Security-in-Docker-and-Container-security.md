Useful commands

docker run ubuntu sleep 3600

ps aux

docker run --user=1000 ubuntu sleep 3600

ps aux

you can get the same result by editing the docker file so it looks like the example below

FROM ubuntu

USER 1000

docker build -t my-ubuntu-image

ps aux

Linux Capabilities as a root user

CHOWN, DAC, KILL, SETFCAP, SETPCAP, SETGID, SETUID, NET_BIND, NET_RAW, MAC_ADMIN,
BROADCAST, NET_ADMIN, SYS_ADMIN, SYS_CHROOT, AUDIT_WRITE, MANY MORE

docker run --privilege ubuntu

Container Security

docker run --user=1001 ubuntu sleep 3600

docker run --cap-add MAC_ADMIN ubuntu

apiVersion: v1

kind: Pod

metadata:

  name: web-pod

spec:

 containers:

      - name: ubuntu

        image: ubuntu

        command: ["sleep", "3600"]

        securityContext:

          runAsUser: 1000

          capabilities:
        
              add: ["MAC_ADMIN"]

 