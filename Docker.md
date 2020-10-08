Docker 

Hyper-v off

command(run as administrator)
bcdedit /set hypervisorlaunchtype auto
bcdedit /set hypervisorlaunchtype off

docker run -d -e DB_EMBEDDED=TRUE --restart=always --network=bridge -t freepbx_linkflow_20201007_seoul
docker run -d -e DB_EMBEDDED=TRUE --restart=always --network=host -t freepbx_linkflow_20201007_seoul

docker load -i freepbx_linkflow_20201007_seoul.tar

