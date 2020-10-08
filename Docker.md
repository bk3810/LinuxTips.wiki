Docker 

Hyper-v off

command(run as administrator)
bcdedit /set hypervisorlaunchtype auto
bcdedit /set hypervisorlaunchtype off

docker run -d -e DB_EMBEDDED=TRUE --restart=always --network=bridge -t freepbx_linkflow_20201007_seoul
docker run -d -e DB_EMBEDDED=TRUE --restart=always --net host -t --name net_host -p 80:8080 freepbx_linkflow_20201007_seoul

docker run -d -e DB_EMBEDDED=TRUE --restart=always -t --name net_bridge -p 80:8080 freepbx_linkflow_20201007_seoul

docker load -i freepbx_linkflow_20201007_seoul.tar

docker network ls

docker network prune


