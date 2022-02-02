This is a list of (hopefully) helpful snippets. Please open an issue if you need help with something that is not listed here.

# Docker Daemon not starting

> `Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?`

If after changing some configuration such as `/etc/docker/daemon.json` the docker daemon doesn't start, you can connect to the WSL image manually using 
`wsl -d clf_dockerinwsl`.
From in there, you can execute this command to manually start the docker daemon: `dockerd -H unix:///var/run/docker.sock -H tcp://127.0.0.1:2375`

This will allow you to see any potential syntax errors or other errors the docker daemon encounters when starting.

# No route to host

> `docker: Error response from daemon: Get "<address>": dial tcp <IP>: connect: no route to host.`

Depending on the IP ranges used by your local networks, there is a chance a collision between the docker network and your local network exists. To avoid that, you can specify a default address pool by modifying your `/etc/docker/daemon.json` like this:

```json
{
  "default-address-pools": [
    {
      "base":"10.10.0.0/16",
      "size":24}
  ]
}
```

# Get all Ports exported by WSL

To get all ports WSL is providing as "localhost"-ports run the following in a elevated powershell:

`Get-Process -Name "wsl*" | %{ Get-NetTCPConnection -OwningProcess $_.id -ErrorAction SilentlyContinue }`