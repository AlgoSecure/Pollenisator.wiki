
Then, run it with the following command, replace <DESIRED_SFTP_PORT> with a port available on your server:

`docker run -p <DESIRED_SFTP_PORT>:22 -p 27017:27017 -d pollenisatorserver`