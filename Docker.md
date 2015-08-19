You can now use Docker as an alternative to a regular install. It has been tested only in Linux so far.

# Install docker

First, you need to install [Docker](https://www.docker.com/). In Debian or Ubuntu you can simply do:

```bash
sudo apt-get install docker
```

# Create database directory

Second, you need to create a directory to store the database if you want to have a persistent session (i.e. to have the same database, even though you stop and restart the Docker image). You can change the path to anything you wish to use. The `chmod 777` is due to the fact that I haven't yet figured out how to map the Docker users to the host system's users. You can restrict access to `770` after the first run if you are worried.

```bash
mkdir ~/dime-db
chmod 777 ~/dime-db
```

# Build the image

```bash
make
docker build -t dime-server .
```

# Run the image

Replace the `~/dime-db` path below with whatever you used when you created the directory above.

```bash
docker run -it -p 8080:8080 -v ~/dime-db:/var/lib/mongodb dime-server
```