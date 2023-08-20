# Step 0 (OS install)
As a superuser run `balenaEtcher-1.10.0-x64.AppImage`

https://etcher.balena.io/

Download DietPi from:

https://dietpi.com/#downloadinfo


# Step 1

`create user`

`adduser murtrag`

`usermod -aG sudo murtrag`

`su murtrag`

`cd`

`sudo apt remove nano`

`sudo apt install vim`

`sudo apt-get update && sudo apt-get upgrade;`

`sudo apt-get install git`

`mkdir downloads`

`cd downloads`

`git clone https://github.com/GreenFrogSB/LMDS.git ./LMDS`

`cd LMDS`

`./deploy.sh`

# Step 2

`sudo usermod -aG docker murtrag`

`mkdir www; cd www;`

`sudo apt-get install openssh-client`

`ssh-keygen -t ed25519 -C "lukasz.czernik@gmail.com"`

`cat /home/murtrag/.ssh/*.pub    # Add this key to github`

`git clone git@github.com:Murtrag/Quiero_regresar_a_casa.git`

`cd Quiero_regresar_a_casa/`

`git checkout master`

`# export DOCKER_CLIENT_TIMEOUT=1200  # timeout if docker container is installing for too long time`

`# export COMPOSE_HTTP_TIMEOUT=1200`

`# docker-compose -f backend/docker-compose.yaml up --detach`

`# docker-compose -f frontend/docker-compose.yaml up --detach`

`# docker-compose -f database/docker-compose.yaml up --detach`

# Step 3

`sudo apt install rsync`



# OS upgrade