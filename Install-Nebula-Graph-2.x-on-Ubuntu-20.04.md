## Install Nebula Graph 2.x on Ubuntu 20.04

Ref https://github.com/vesoft-inc/nebula-docs-cn/blob/master/docs-2.0/4.deployment-and-installation/2.compile-and-install-nebula-graph/2.install-nebula-graph-by-rpm-or-deb.md

```
wget https://github.com/vesoft-inc/nebula-graph/releases/download/v2.0.0-rc1/nebula-graph-2.0.0-rc1.ubuntu2004.amd64.deb

sudo dpkg -i nebula-graph-2.0.0-rc1.ubuntu2004.amd64.deb
```

```
wget https://github.com/vesoft-inc/nebula-console/releases/download/v2.0.0-ga/nebula-console-linux-amd64-v2.0.0-ga

sudo mv nebula-console-linux-amd64-v2.0.0-ga /usr/local/bin/nebula-console
chmod +x /usr/local/bin/nebula-console
```
