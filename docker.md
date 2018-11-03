# per creare l'immagine container
    docker build .

# per creare la build di AuditTool
    meteor build --architecture=os.linux.x86_64 ../
    docker run -e MONGO_URL=mongodb://192.168.1.118 -e ROOT_URL=http://localhost -v /opt/AuditTool:/bundle d4360901d91c

# access to container
    docker exec -it e344e1b2d225 bash
