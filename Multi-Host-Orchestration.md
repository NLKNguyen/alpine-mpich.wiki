Multi-Host Orchestration with Docker Swarm Mode
===============

Sample screencasts:

**Provision Docker hosts in the cloud & create Swarm mode**

*Note*: this is just Docker Swarm mode cluster setup and is independent of MPI cluster deployment. For testing purpose, you can simply `$ docker swarm init` at your local machine to make it a Docker Swarm manager node and follow the steps in the next screencast.  

[![asciicast](https://asciinema.org/a/93100.png)](https://asciinema.org/a/93100)

**MPI cluster deployment in Docker Swarm mode**
[![asciicast](https://asciinema.org/a/93120.png)](https://asciinema.org/a/93120)

Documentation is not ready yet, but the commands are pretty much equivalent to single-host orchestration but use ./swarm.sh instead of ./cluster.sh 


// TODO