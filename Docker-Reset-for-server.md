# Reset Docker container and volume

Remove Containers
```bash
sudo docker ps -a
sudo docker stop <container-id>
docker rm -v <container-id>
```
Remove volumes
```bash
docker volume ls
docker stop <volume-name>
docker rm -v <volume-name>
```
