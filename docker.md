    meteor build --architecture=os.linux.x86_64 ../
    docker run -v bundle:/data --name helper busybox true
    docker cp ../AuditTool.tar.gz helper:/data
    docker rm helper

    docker run -v /bundle d4360901d91c




