container layer     layer 6. Container Layer

docker run <name>/my-custom-app

image Layers   

Layer 5. Update Entrypoint with "flask" command

Layer 4. Source code

Layer 3. Changes in pip packages

Layer 2. Changes in apt packages

Layer 1. Base Ubuntu Layer

docker build Dockerfile -t <name>/my-custom-app

now that you have done the steps up above the files in the read only section will not be able to be edited, and any new files will appear in the container layer and you will be able to read and write

how to create a volume

docker volume create data_volume

docker run -v data_volume:/var/lib/mysql mysql

docker run -v data_volume2:/var/lib/mysql mysql

docker run -v /data/mysql:/var/lib/mysql mysql

common storage drivers

AUFS, ZFS, BTRFS, DEVICE mapper, Overlay, Overlay2

common Volume Drivers

Local, Azure File Storage, Convoy, Digital Ocean Block Storage, Flocker, Gce-docker, GlusterFS, NetApp, RexRay, Portworx, VMware vSphere Storage


docker run -it \

--name mysql