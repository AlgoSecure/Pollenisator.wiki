**You can skip this step if a server is already installed in your network.**

The server consists of 2 services : Mongo database and SFTP.

# Docker install

Install docker *https://docs.docker.com/install/*

The server docker is not as secured as a manual install:
* No SSL for Mongo connection
* No password for Mongo connection

It is supposed to be used for testing or simple needs.

If you need a long-term install, or more secure, jump to the second section of this page [Manual install](#Manual)

First clone the git repo:

`$ git clone https://dev.algosecure.fr/BarreF/Pollenisator.git`

`$ cd Pollenisator/server`

To build the docker, use this command (**DO NOT** forget to change the SSHPASSWORD argument):

`docker build --build-arg SSHPASSWORD=pollenisator123 -t pollenisatorserver . --no-cache`

Finally, copy the `config/clientSample.cfg` configuration file : 

`$ cp config/clientSample.cfg config/client.cfg`

Then, modify the `config/client.cfg` and `worker/config/client.cfg`
```
sftp_password:<SSHPASSWORD> # The password used when building the docker
sftp_port:<DESIRED_SFTP_PORT>
```

# Manual Install

[Install Mongo](https://dev.algosecure.fr/BarreF/Pollenisator/wikis/How-to-setup/Install-Server/Install-Mongo)

[Install SFTP](https://dev.algosecure.fr/BarreF/Pollenisator/wikis/How-to-setup/Install-Server/Install-SFTP)