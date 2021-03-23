## Install Nebula Graph 2.x on Ubuntu 20.04

Ref https://docs.nebula-graph.io/2.0/4.deployment-and-installation/2.compile-and-install-nebula-graph/2.install-nebula-graph-by-rpm-or-deb/

```
wget https://github.com/vesoft-inc/nebula-graph/releases/download/v2.0.0-rc1/nebula-graph-2.0.0-rc1.ubuntu2004.amd64.deb

sudo dpkg -i nebula-graph-2.0.0-rc1.ubuntu2004.amd64.deb
```

Ref https://docs.nebula-graph.io/2.0/2.quick-start/3.connect-to-nebula-graph/#use_nebula_console_to_connect_to_nebula_graph

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v2.0.0-ga/nebula-console-linux-amd64-v2.0.0-ga

sudo mv nebula-console-linux-amd64-v2.0.0-ga /usr/local/bin/nebula-console
sudo chmod +x /usr/local/bin/nebula-console
```
