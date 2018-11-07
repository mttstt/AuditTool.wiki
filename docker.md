docker run -e MONGO_URL=mongodb://172.20.0.1:27017/audittool -r ROOT_URL=http://localhost mttstt/audittool:0.0.10

# per creare l'immagine container
    docker build .

# per creare la build di AuditTool
    meteor build --architecture=os.linux.x86_64 ../
    docker run -e MONGO_URL=mongodb://192.168.1.118 -e ROOT_URL=http://localhost -v /opt/AuditTool:/bundle d4360901d91c

# access to container
    docker exec -it e344e1b2d225 bash




# HowTo install last version of docker CE on RHEL 7.x
https://nickjanetakis.com/blog/docker-tip-39-installing-docker-ce-on-redhat-rhel-7x

(container-selinux-2.42-1.gitad8f0f7.el7.noarch.rpm) at date 5/11/2018


# HowTo install last version of docker-compose on RHEL 7.x
https://docs.docker.com/compose/install/