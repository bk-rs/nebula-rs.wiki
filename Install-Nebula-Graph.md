# Install Nebula Graph

## Install Nebula Graph 3.x on Ubuntu 20.04

Ref https://docs.nebula-graph.io/3.6.0/2.quick-start/2.install-nebula-graph/

```
wget https://oss-cdn.nebula-graph.io/package/3.6.0/nebula-graph-3.6.0.ubuntu2004.amd64.deb

sudo dpkg -i nebula-graph-3.6.0.ubuntu2004.amd64.deb

/usr/local/nebula/bin/nebula-graphd --version

sudo /usr/local/nebula/scripts/nebula.service start all
```

Ref https://docs.nebula-graph.io/3.6.0/2.quick-start/3.connect-to-nebula-graph/

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v3.6.0/nebula-console-linux-amd64-v3.6.0

sudo mv nebula-console-linux-amd64-v3.6.0 /usr/local/bin/nebula-console-v3
sudo chmod +x /usr/local/bin/nebula-console-v3

nebula-console-v3 -v

nebula-console-v3 -addr 127.0.0.1 -port 9669 -u root -p password
```
