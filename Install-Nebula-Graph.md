# Install Nebula Graph

## Install Nebula Graph 3.x on Ubuntu 20.04

Ref https://docs.nebula-graph.io/3.3.0/2.quick-start/2.install-nebula-graph/

```
wget https://oss-cdn.nebula-graph.com.cn/package/3.3.0/nebula-graph-3.3.0.ubuntu2004.amd64.deb

sudo dpkg -i nebula-graph-3.3.0.ubuntu2004.amd64.deb

/usr/local/nebula/bin/nebula-graphd --version
```

Ref https://docs.nebula-graph.io/3.3.0/2.quick-start/3.connect-to-nebula-graph/

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v3.3.1/nebula-console-linux-amd64-v3.3.1

sudo mv nebula-console-linux-amd64-v3.3.1 /usr/local/bin/nebula-console-v3
sudo chmod +x /usr/local/bin/nebula-console-v3

nebula-console-v3 -v

nebula-console-v3 -addr 127.0.0.1 -port 9669 -u root -p password
```

## Install Nebula Graph 2.x on Ubuntu 20.04

Ref https://docs.nebula-graph.io/2.6.2/2.quick-start/3.connect-to-nebula-graph/

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v2.6.0/nebula-console-linux-amd64-v2.6.0

sudo mv nebula-console-linux-amd64-v2.6.0 /usr/local/bin/nebula-console-v2
sudo chmod +x /usr/local/bin/nebula-console-v2

nebula-console-v2 -v

nebula-console-v2 -addr 127.0.0.1 -port 9669 -u root -p password
```

