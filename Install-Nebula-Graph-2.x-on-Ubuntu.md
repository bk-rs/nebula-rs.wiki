## Install Nebula Graph 2.x on Ubuntu 20.04

Ref https://docs.nebula-graph.io/2.6.2/2.quick-start/2.install-nebula-graph/

```
wget https://oss-cdn.nebula-graph.com.cn/package/2.6.2/nebula-graph-2.6.2.ubuntu2004.amd64.deb

sudo dpkg -i nebula-graph-2.6.2.ubuntu2004.amd64.deb
```

Ref https://docs.nebula-graph.io/2.6.2/2.quick-start/3.connect-to-nebula-graph/

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v2.6.0/nebula-console-linux-amd64-v2.6.0

sudo mv nebula-console-linux-amd64-v2.6.0 /usr/local/bin/nebula-console
sudo chmod +x /usr/local/bin/nebula-console
```
