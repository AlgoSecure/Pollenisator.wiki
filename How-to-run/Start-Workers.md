On each worker you want to start

`$ cd ~/Pollenisator`

# Docker Installed

If the mongo database runs on localhost you have to run

`$ docker run --net=host -ti pollenisator /bin/bash`

`$ ./startWorker`

Otherwise, use those commands:

`$ docker run -ti pollenisator /bin/bash`

`$ ./startWorker`

# Manually installed

`$ ./startWorker.sh`