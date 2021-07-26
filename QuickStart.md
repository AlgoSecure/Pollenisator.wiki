# Quick start

*Warning* : the docker install provide a default weak admin password, you must change it as soon as possible using a pollenisator client like https://github.com/AlgoSecure/PollenisatorGUI


## Server docker

### Install docker hosting pollenisator API

Clone the repo if not already done:

`$ git clone https://github.com/AlgoSecure/Pollenisator && cd Pollenisator`

Build the docker in Pollenisator folder:

`$ docker build -t pollenisatorapi . `

Run the docker and choose the port that will be listening:

`$ docker run -p <DESIRED_PORT>:5000 -d pollenisatorapi`

You are good to go =) navigate to http://localhost:<DESIRED_PORT>/ and you should see "*Api working*"

### Install and run the client

In order to use pollenisator, you will need a client to interact easily with the API.

A GUI can be found with a dedicated wiki here (https://github.com/AlgoSecure/PollenisatorGUI)


### Install worker

Workers are optional but help quickstart the use of tools from the GUI as the worker docker comes with many tools pre-configured

The Worker repository with a dedicated wiki is here (https://github.com/fbarre96/PollenisatorWorker/)

