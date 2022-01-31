Currently, this site is just a placeholder. Sorry! Please open an issue if you need help with something.

# Docker Daemon not starting

> `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?`

If after changing some configuration such as `/etc/docker/daemon.json` the docker daemon doesn't start, you can connect to the WSL image manually using 
`wsl -d clf_dockerinwsl`.
From in there, you can execute this command to manually start the docker daemon: `dockerd -H unix:///var/run/docker.sock -H tcp://127.0.0.1:2375`

This will allow you to see any potential syntax errors or other errors the docker daemon encounters when starting.