## Overview
`runtime-bridge` provides a Cloud Native RPC interface to manage `pRuntime` workers' lifecycle through Redis. It is intended to replace [pHost](https://github.com/Phala-Network/phala-blockchain/tree/master/standalone/phost) in most scenarios.

* Before submitting issues, please：
  * ensure you're running the latest image from Dockerhub;
  * ensure you have connected to the correct database and Substrate endpoints;
  * ensure networking between components;
  * ensure you have already acknowledged in Linux, Node.js and Container technologies.

### Storage Requirements
* A high-end PCI-E 4.0 x4 SSD with big cache and great random I/O performance is recommended;
* Space usage for each block in average:
  * 25 KiB using LevelDB,
  * 18 KiB using RocksDB.

### Development Phala Substrate Endpoint

The `poc4.phala.network` endpoint for general purpose mining test is too old to be compatible with `runtime-bridge`.

The docker image of the dev chain is available on Dockerhub([phalanetwork/phala-dev-node](https://hub.docker.com/r/phalanetwork/phala-dev-node)).

The dev chain is under actively development，**it could be reset in anytime**，please update node container and delete `data/0` and `data/1` in the `runtime-bridge` volume.

To get PHA coins on the development network, please contact `support@phala.network` with your account address.

## Deployment

### via Docker Compose

#### Requirements

* Docker 20.10 or newer
* Docker Compose 1.29 or newer


**The version of docker in Ubuntu's default apt sources is too old，follow [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/) and [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/) to get latest Docker and Docker Compose.**

#### Prep.

1. Don't clone the whole repository, create a folder for the deployment envrionment, then create `docker-compose.yml` which is edited from [here](https://raw.githubusercontent.com/Phala-Network/runtime-bridge/master/docker/testing/bridge/docker-compose.example.yml)(e.g. change the substrate endpoint to `ws://192.168.100.100:9944/`);
2. Run `docker-compose pull` to get latest docker images；
3. Run `docker-compose run --no-deps --use-aliases --entrypoint "pnpm db_init" fetch` to initialize databases；
4. Run `cat data.json | docker-compose run --no-deps --use-aliases --entrypoint "pnpm add_machines" lifecycle` to add workers, please refer the [example json](https://raw.githubusercontent.com/Phala-Network/runtime-bridge/master/docker/development/bridge/test_data.json), the last line of `STDOUT` should contain generated account informations.

#### Start services

* `docker-compose up -d redis io`
* `docker-compose up -d fetch`
  * this component fetches block data and build caches locally.
* `docker-compose up -d trade`
  * this component make transactions on the chain;
  * this component is design to work as a cluster, but not tested yet in this scenario.
* `docker-compose up -d lifecycle`
  * this component manages lifecycle and states of workers.
* Notice：`runtime-bridge` uses RocksDB/LevelDB which is thread-safe，thus `io` can only keep one instance running while they rely on the random I/O performance of the filesystem.


### Run directly(UNRECOMMENDED)
This method is for development.

#### Requirement

* Redis 5 or newer
* Node.js 14 (Latest LTS)
* Local Phala Node

#### Set up dependencies and generate Protobuf interfaces
```bash
  git submodule init
  git submodule update
  pnpm install
  pnpm proto:build
```

#### The entrypoint

Run `pnpm node -- --experimental-json-modules --es-module-specifier-resolution=node --harmony-top-level-await src/index` to start components, it receives environment variables as parameters.

#### Parameters

```yaml
  - NODE_ENV=development # testing或development
  - PHALA_MODULE=fetch # components to start: fetch, trade, lifecycle
  - PHALA_LOGGER_LEVEL=debug
  - PHALA_DB_PREFIX=/var/data # path of DB
  - PHALA_MAIN_CHAIN_ENDPOINT= # WebSocket endpoint for parachain, not used yet
  - PHALA_CHAIN_ENDPOINT=wss://path.to.phala.node/ws # WebSocket endpoint for Phala node
  - PHALA_REDIS_ENDPOINT=redis://redis:6379/ # Redis endpoint
  - PHALA_DB_HOST=io # host(IP or FQDN) for io component
  - PHALA_DB_PORT_BASE=9000 # base number for the io component
```

## Using the Redis RPC

RPC and type definitions are available in [https://github.com/Phala-Network/runtime-bridge-proto/blob/main/message.proto](https://github.com/Phala-Network/runtime-bridge-proto/blob/main/message.proto).

Due to the actively development, anything in this project will change without noticing, detailed usage documents will be provided as soon as the new mining mechanism be merged.

## FAQ

### About the Redis connection

* Redis is used to maintain the queue and communicate between components, it allows unauthorized access by default, **DO NOT EXPOSE IT TO THE INTERNET DIRECTLY**.

### Linux kernel tuning

It's unnecessary to do the tuning during development and testing.

When there are more than 500 workers in the setup, the machine running the `lifecycle` component should be tuned to be able to maintain huge amount of TCP connections，[an example](https://github.com/Phala-Network/runtime-bridge/tree/master/system/bridge/etc/sysctl.d) is provided for referring, be ware that we can not provides support of the Linux kernel and your actual environment.

