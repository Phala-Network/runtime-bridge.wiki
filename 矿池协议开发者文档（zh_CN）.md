## 前言

本项目提供一个符合云原生规范、基于redis的矿机集群管理RPC API的服务，最终目的在是不需要开发者对本项目进行代码修改的情况下，直接将本项目部署在容器中即可提供其他项目调用的RPC。同时，本项目将在大部分场景下替代[pHost](https://github.com/Phala-Network/phala-blockchain/tree/master/standalone/phost)。

`runtime-bridge`、本文档及相关讨论仅服务于有二次开发能力的开发者，**如果您是普通用户，请联系客服进入我们的一般矿工交流群**。


* 提问前请先：
  * 确保当前运行prb的是Dockerhub上最新的开发版本；
  * 确保数据库、缓存的连接信息格式没有错误（可参照git repo中例子）；
  * 确保各组件、数据库和缓存间通过内网连接且防火墙配置正确；
  * 系统学习Linux和Docker相关的运维知识；

### 开发节点

目前供普通矿工参与测试的`poc4.phala.network`节点由于版本过旧，不兼容`runtime-bridge`。

我们提供了dev链的Docker镜像（[phalanetwork/phala-dev-node](https://hub.docker.com/r/phalanetwork/phala-dev-node)），您需要在本地部署dev链的全节点。官方版本的Polkadot.js Apps已对其进行了兼容，可自行编译使用。

我们正在对dev链积极地进行开发调试工作，**因此dev链可能会随时重置，请时刻注意区块高度**，当dev重置后，请检查镜像是否有更新，并需要删除`runtime-bridge`数据目录下的`data/0`与`data/1`以清除旧链数据。

当前dev链的主节点运行在Google Cloud上，**请自行解决网络连接性**问题。


## 部署

如以下部署说明与Github上的说明有出入，请以[Github上的说明](https://github.com/Phala-Network/runtime-bridge/blob/master/README.md)为准。

### 通过Docker Compose运行

#### 需求

* Docker 20.10或更新版本
* Docker Compose 1.29或更新版本


**Ubuntu自带源中docker版本过低，请按照 [https://docs.docker.com/engine/install/](https://docs.docker.com/engine/install/) 和 [https://docs.docker.com/compose/install/](https://docs.docker.com/compose/install/) 正确安装最新版的Docker和Docker Compose。**

#### 准备工作

1. 不需要下载项目代码，为环境创建一个新的文件夹，创建一个`docker-compose.yml`文件，[内容请从此处下载](https://raw.githubusercontent.com/Phala-Network/runtime-bridge/master/docker/testing/bridge/docker-compose.example.yml)并在其中修改本地节点地址（如：`ws://192.168.100.100:9944/`）;
2. 在当前目录运行`docker-compose pull`获取最新镜像；
3. 运行`docker-compose run --no-deps --use-aliases --entrypoint "pnpm db_init" fetch`以初始化数据库；
4. 运行`cat data.json | docker-compose run --no-deps --use-aliases --entrypoint "pnpm add_machines" lifecycle`添加矿机，json格式请参考[此处](https://raw.githubusercontent.com/Phala-Network/runtime-bridge/master/docker/development/bridge/test_data.json)，`STDOUT`的最后一行为添加的矿机的账号信息的JSON，您需要为生成的账号进行充值。

#### 启动服务

* `docker-compose up -d redis`
* `docker-compose up -d fetch`
  * 该服务用于获取链上区块并在本地缓存。
* `docker-compose up -d trade`
  * 该服务用于在链上发交易。
  * 在设计时已考虑同时运行多个实例，但是还未在此场景进行过测试。
* `docker-compose up -d lifecycle`
  * 该服务用于管理矿机状态
* 注：`runtime-bridge`使用的RocksDB为线程安全模型，且其依赖文件系统的I/O性能，因此`fetch`和`lifecycle`组件只可运行一个instance并要求硬盘有足够好的随机读写性能。


### 直接在本机运行（不推荐）

#### 需求

* Redis 5或更新版本
* Node.js 14（或最新的LTS版本）
* 本地全节点

#### 程序入口

各组件均通过运行`pnpm node -- --experimental-json-modules --es-module-specifier-resolution=node --harmony-top-level-await src/index`以启动，启动参数以环境变量的方式传入。

#### 环境变量

```yaml
  - NODE_ENV=development # Node环境，testing或development
  - PHALA_MODULE=fetch # 启动的组件，fetch, trade, lifecycle
  - PHALA_LOGGER_LEVEL=debug
  - PHALA_DB_PREFIX=/var/data # 数据库位置
  - PHALA_MAIN_CHAIN_ENDPOINT= # 平行链Websocket节点地址，暂不需要
  - PHALA_CHAIN_ENDPOINT=wss://path.to.phala.node/ws # Phala Websocket节点地址
  - PHALA_REDIS_ENDPOINT=redis://redis:6379/ # redis地址
```


## 注意事项

### Redis连接

* 组件间队列通信、组件间RPC通信以及作为API的RPC通信均使用Redis且默认不设鉴权，请保证网络环境的安全性，**切勿将redis端口直接暴露至公网**。

### Linux内核参数

开发、测试时无需修改内核参数。

当生产环境拥有大量（大于500台）矿机的时候，运行`lifecycle`组件的机器需要按照会同时维持大量TCP连接的情况适当调整内核参数，[git repo内的配置](https://github.com/Phala-Network/runtime-bridge/tree/master/system/bridge/etc/sysctl.d)仅供参考，我们没有能力对您的环境进行Linux内核相关的技术支持。


## 开发进度（随时更新）

- [x] 更换数据库为rocksdb
- [x] 将pruntime全量更新block数据改为更新kv statement diff
- [x] 适配新的经济模型和挖矿模型
  - [x] 等待链完成新模型实现
- [ ] 适配从平行链获取数据
- [x] 更新重构后的文档
- [ ] 重构：Redis RPC全部实现
- [x] 重构：fetch
- [x] 重构：trade
- [x] 重构：lifecycle
- [ ] `runtime-bridge-moniter`（基于网页的管理界面）
  - [x] 展示矿机链上状态
  - [ ] 增加/禁用机器
  - [ ] kick
  - [ ] 自动充值
- [ ] 公共矿池架构的简单示例实现


