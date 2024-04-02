# Running Containers

## Starting frontend
* **Dev container**

`docker-compose -f frontend/docker-compose.yaml up`

* **Prod container**

`docker-compose -f frontend/docker-compose.prod.yaml up --detach`


## Starting backend

* **Dev container**

`docker-compose -f backend/docker-compose.yaml up`

* **Prod container**

`docker-compose -f backend/docker-compose.prod.yaml up --detach`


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

# Update frontend build

## Host:

`npm run build`

`git add -A`

`git commit -m "Update build"`

`git push ...`



## Server:


`git pull ...`

`docker-compose -f frontend/docker-compose.yaml down`

`docker-compose -f frontend/docker-compose.prod.yaml up --build --detach`


