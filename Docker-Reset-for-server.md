# Reset Docker container and volume

Remove Containers
```bash
sudo docker ps -a
sudo docker stop <container-id>
sudo docker rm -v <container-id>
```
Remove volumes
```bash
sudo docker volume ls
sudo docker stop <volume-name>
sudo docker rm -v <volume-name>
```
Deploy
```bash
sudo docker compose up --build -d
sudo docker compose logs -f app
```
