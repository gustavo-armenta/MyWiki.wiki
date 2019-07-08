### Cleanup
```
$containers=docker ps --filter status=exited --format "{{.ID}}"
foreach($container in $containers) {
    docker rm -f $container
}

$images=docker images --format "{{.ID}}" --filter "dangling=true"
foreach($image in $images) {
    docker rmi -f $image
}

docker rmi $(docker images -f "dangling=true" -q)
docker rmi $(docker images -f "before=d0036dfdb3e1" -f "since=4fadc0e2a193" -q)
```

```
# Get ip address
docker inspect -f {{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}} container_id
# Open a command prompt
docker exec -it container_id powershell
```
