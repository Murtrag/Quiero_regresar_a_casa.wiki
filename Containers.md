# Running Containers

## Starting frontend
* **Dev container**

`docker-compose -f frontend/docker-compose.yaml up`

* **Prod container**

`docker-compose -f frontend/docker-compose.prod.yaml up --detach`


## Starting backend

* **Dev container**

`docker-compose -f frontend/docker-compose.yaml up`

* **Prod container**

`docker-compose -f frontend/docker-compose.prod.yaml up --detach`


## Starting database

* **Dev container**

`docker-compose -f database/docker-compose.yaml up`

* **Prod container**

`docker-compose -f database/docker-compose.prod.yaml up --detach`


# Debuging Containers

* **Start session**

`docker exec -it <container_name> bash`

* **Watch logs**

`docker logs -f <container_name>`


