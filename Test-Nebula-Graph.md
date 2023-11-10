# Test Nebula Graph

## Test Nebula Graph 3.x

```
cd ~
git clone --branch v3.3.0 git@github.com:vesoft-inc/nebula-docker-compose.git nebula-docker-compose-v3
cd nebula-docker-compose-v3
docker-compose up -d
cd
```

```
cargo run -p nebula-demo-tokio --bin nebula_demo_tokio_v3_graph_client 127.0.0.1 9669 root 'password'
cargo run -p nebula-demo-tokio --bin nebula_demo_tokio_v3_bb8_graph_pool 127.0.0.1 9669 root 'password'
```
