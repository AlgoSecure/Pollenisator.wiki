# Quick start

**Warning**: Server docker install is not safe to use if exposed to malicious attackers. The database is not password protected so anyone that can connect to your docker will be able to execute code in the docker and see the results of any security tool done previously on this worker.

**Warning 2**: This section name should be easy start, not quick start. The docker is quite slow to build as it will have to install a set of security tool as well as a mongo and sftp server. (6 minutes with a high speed fiber connection)

## All in one docker

### Install docker hosting server+worker

Clone the repo if not already done:

`$ git clone https://github.com/AlgoSecure/Pollenisator`

Go to All in one directory

`$ cd Pollenisator/AllInOne`

Choose 2 free ports on your localhost for SFTP and mongo protocol (default 2222 and 27017).

Edit worker configuration file:

`$ nano config/client.cfg`

And edit **mongo_port** and **sftp_port** accordingly

Build the AllInOne docker:

`$ docker build -t allinone-pollenisator .`

Run the docker, replace <SFTP_PORT> and <MONGO_PORT> to reflect your config file:

```docker run -p 127.0.0.1:<SFTP_PORT>:22 -p 127.0.0.1:<MONGO_PORT>:27017 -v `pwd`/results:/etc/Pollenisator/files/results -d allinone-pollenisator```


You are good to go =)

### Install and run the client

In another terminal, go to the pollenisator folder and [install the client](https://github.com/Algosecure/Pollenisator/wiki/Install-Client)

Then run it

`$ python3 pollenisator.py`

Connect to the server with:
* Host : 127.0.0.1
* Mongo Port : <MONGO_PORT>
* SSL : Uncheck
* Mongo username : _empty_
* Mongo password : _empty_
* SFTP Port : <SFTP_PORT>
* SFTP username : pollenisator
* SFTP password : pollenisator123

**Note:** replace `<MONGO_PORT>` and `<SFTP_PORT>` with the port exposed in the docker run command (22222 and 27017 in this doc),

If it is the first run, accept when a popup asks you to import the default command set.

## Separate dockers

### Install Server

Install the [server (docker mode)](https://github.com/Algosecure/Pollenisator/wiki/Install-Server)

And run it with the following command and replace `<SFTP_PORT>` with any available port on your machine.

`$ docker run -p <SFTP_PORT>:22 -p 27017:27017 -d pollenisatorserver`

### Install worker

Install the [worker (docker mode)](https://github.com/Algosecure/Pollenisator/wiki/Install-Workers)

Then run it 

`$ docker run ---net=host -ti pollenisator /bin/bash`

And edit the config/client.cfg file with the following informations

`$ nano config/client.cfg`

```
{
"host":"127.0.0.1",
"mongo_port":"27017",
"sftp_port":"<SFTP_PORT>",
"ssl":"False",
"user":"",
"password":"",
"sftp_user":"pollenisator",
"sftp_password":"<SFTP_PASSWORD>"
}

```

**Note:** replace `<SFTP_PORT>` and `<SFTP_PASSWORD>`  with the port and SSHPASSWORD given in the server build

Then, run the worker

`$ ./startWorker.sh`
