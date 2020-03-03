More coming soon...
* 提供基于云的SaaS服务。

### 2020/07 v1.3.0
* 提供嵌入式的SDK，支持在单片机上直接发布事件。第一个版本适配Tiny OS。
* weevent-client.jar提供异步发布事件的接口。
* MQTT支持持久化订阅。
* 将文件传输相关的功能从weevent-broker.jar分离，独立为weevent-file.jar。
* 将JMS相关的功能从weevent-client.jar分离，独立为weevent-jms.jar。

### 2020/03 v1.2.0
* 提供不需要部署服务，直接集成进业务服务的weevent-core.jar。
* 支持异步接口，大幅提升发布事件的TPS。
* 支持通过外部账号发布事件，以及对应的权限控制。
* Processor规则引擎支持用户自定义的Timer Schedule任务。
* 支持通过订阅发布的方式传输GB级别的大文件，同时进行区块链存证。
* 服务集群方案从Nginx + Zookeeper升级为统一网关方案Spring Cloud Gateway + Zookeeper。
* 支持访问使用国密的区块链节点。
* 提供内置的H2内存数据库支持，快速安装的版本默认使用H2数据库。

### 2019/10 v1.1.0
* 新增Processor模块，支持实时流计算，实现IFTTT规则引擎。
* 适配Fabric，以插件的形式加载底层区块链依赖。
* 优化solidity合约，提升数据存储效率。提供数据向前兼容的升级方案。
* Governance优化，提供用户试图授权，数据分析增强。

### 2019/07 v1.0.0
* 支持FISCO BCOS 2.0，提供基于多群组的用户隐私方案。
* Governnance增加账号模块提升访问安全，使用多视图的方式管理不同的区块链。
* 支持Docker镜像部署。
* 支持内置的MQTT协议，不再使用Mosquitto桥接方案。
* 发布事件支持自定义属性，支持通配符和批量订阅。
* 优化订阅逻辑逻辑，大幅降低对区块链节点的访问。

### 2019/04 v0.9.0
* Broker服务，提供事件发布订阅pub/sub功能，事件主题的CRUD管理。
* 支持RESTFul/JsonRPC/STOMP/MQTT等多种接入协议。
* Governance服务，通过Web端管理主题以及查看订阅列表，提供区块链的节点和交易记录查询。
* 以jar包格式提供的Java SDK。
* 一键打包安装以及各种接入sample。
