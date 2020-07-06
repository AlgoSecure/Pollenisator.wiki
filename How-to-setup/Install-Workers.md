If not cloned yet on each machine, clone it:

`$ git clone https://dev.algosecure.fr/BarreF/Pollenisator.git`

`$ cd Pollenisator`

This docker takes me ~9 minutes to install on a 10 Mbps connection and 5 minutes to install on high speed connection (255 Mbps).

It comes with all the tools described in [this page](https://dev.algosecure.fr/BarreF/Pollenisator/wikis/Default-tools)

`$ cd worker`

Build the docker using this command:

`$ docker build -t pollenisator .`
