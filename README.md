# docker-networking

In this task I will be practicing networking in docker.

### Create a new Network

We will create a new bridge network named `app-net` using the following command 
```sh
docker network create --driver bridge app-net
 861f6181f97f6eb6c18afd53adbe3177cb9132a60fe51ee201c1d9fcaf15cd78
```

The hash shown after executing the command indicates that the network was created
to verify more we can use the following command:
```sh
docker network ls
	NETWORK ID     NAME      DRIVER    SCOPE
	861f6181f97f   app-net   bridge    local
```

---

### Run First Image
we will use a docker image named `hashicorp/http-echo` 

```sh
docker run -d --name=http_echo --network=app-net hashicorp/http-echo
```
#### Explanation:
- `docker run -d`: means run the container in background.
- `--name=http_echo`: specify a name for the container makes it easier to manage.
- `--network=app-net`: make it use the network `app-net` that we created earlier.
- `hashicorp/http-echo`: is the image name.

---
### Run Second Image
we will use a docker image named `curlimages/curl:8.5.0`
```sh
docker run --rm --name=curl --network=app-net curlimages/curl:8.5.0 -s http://http_echo:5678
```

#### Explanation:
- `docker run --rm`: means delete the container after it stops running.
- `--name=curl`: specify a name for the container makes it easier to manage.
- `--network=app-net`: make it use the network `app-net` that we created earlier.
- `curlimages/curl:8.5.0`: is the image name.
- `-s http://http_echo:5678`: regular curl command arguments.

> [!tip]
> Notice how we used the other image name we specified earlier to reference it.

---

![](img_3.png)


> [!warning]
> Notice how the image is unreachable to the host via the DNS name but IT IS Reachable via the IP address of the container. 



