Welcome to the home-assistant wiki!

# Here is howto install a home assistant docker container on a raspberry pi 4

## Install docker: 

`sudo apt-get update && sudo apt-get upgrade`

`curl -fsSL https://get.docker.com/ -o get-docker.sh`

`sudo sh get-docker.sh`

`sudo usermod -aG docker pi`

Create a container for Home assistant:

`sudo docker run --init -d --name="home-assistant" -e TZ=Europe/Amsterdam -v /home/pi/ha:/config --net=host homeassistant/raspberrypi4-homeassistant:stable`

## Get and install IOTStack 

If you don't have Git yet:

`sudo apt-get install git`

Then:

`git clone https://github.com/gcgarner/IOTstack.git ~/IOTstack`

`cd ~/IOTstack`

`./menu.sh`

`docker-compose up`