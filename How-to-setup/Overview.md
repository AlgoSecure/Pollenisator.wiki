# Setup guide <a name="setup-guide"></a> #

This setup guide was originally redacted on ubuntu 16.04 /18.04

## Lexic

* Server : The server is the pollenisator API connected to a mongo database

* Client : For now it is the pollenisatorGUI python client. It interacts with the API to launch tools and get data. It can launch a worker docker for you

* Worker : A worker is a docker / computer where all the tools you want to run are installed. Those worker will launch them on the target and send the resulting data to the server.


## Architecture Overview

![architecture](uploads/b91dfd7aa8cd738f86dbae51b8fc3194/architecture.png)

There can be 1 or + workers, 1 or + pollenisator client connected to 1 server
The server can be docker installed in which case the mongo database will be inside the docker.

Worker(s) can run the command that are ready to fire and push results to the server.

The server will analyze the data using its plugins and edit/add objects in the database.

Then the clients will be informed to update through the socketio module and will refresh.