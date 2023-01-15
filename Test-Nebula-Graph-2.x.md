## Test Nebula Graph 2.x

```
cd ~
git clone --branch v2.6 git@github.com:vesoft-inc/nebula-docker-compose.git nebula-docker-compose-v2
cd nebula-docker-compose-v2
docker-compose up -d
cd

cd ~
git clone --branch v2 git@github.com:vesoft-inc/nebula-studio.git nebula-studio-v2
cd nebula-studio-v2
npm install
NODE_OPTIONS=--openssl-legacy-provider npm run dev
cd
```

```
open http://127.0.0.1:7001/
172.17.0.1:9669
user
password
```

