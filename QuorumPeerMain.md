Welcome to the zookeeper-main wiki!
### QuorumPeerMain
* 集群启动入口

#### 读取zoo.cfg配置文件
```java
protected void initializeAndRun(String[] args)
        throws ConfigException, IOException
    {
        QuorumPeerConfig config = new QuorumPeerConfig();
        if (args.length == 1) {
            config.parse(args[0]);
        }

        // Start and schedule the the purge task
        // 启动autopurge任务
        //清理snapshot和log，保留最近SnapRetainCount个snapshots
        //每PurgeInterval个小时运行
        DatadirCleanupManager purgeMgr = new DatadirCleanupManager(config
                .getDataDir(), config.getDataLogDir(), config
                .getSnapRetainCount(), config.getPurgeInterval());
        purgeMgr.start();

        // 决定是standalone还是Distributed运行模式
        if (args.length == 1 && config.servers.size() > 0) {
            //启动集群
            runFromConfig(config);
        } else {
            LOG.warn("Either no config or no quorum defined in config, running "
                    + " in standalone mode");
            // there is only server in the quorum -- run as standalone
            //启动单节点zk
            ZooKeeperServerMain.main(args);
        }
    }

```

#### QuorumPeerMain启动流程

```java
public void runFromConfig(QuorumPeerConfig config) throws IOException {
      try {
          ManagedUtil.registerLog4jMBeans();
      } catch (JMException e) {
          LOG.warn("Unable to register log4j JMX control", e);
      }
  
      LOG.info("Starting quorum peer");
      try {
          //连接工厂，默认NIOServerCnxnFactory
          ServerCnxnFactory cnxnFactory = ServerCnxnFactory.createFactory();
          //初始化主线程，打开selector，并bind端口，打开NIO的ACCEPT通知
          cnxnFactory.configure(config.getClientPortAddress(),
                                config.getMaxClientCnxns());
  
          quorumPeer = new QuorumPeer();
          quorumPeer.setClientPortAddress(config.getClientPortAddress());

          //2个文件，log和data文件
          quorumPeer.setTxnFactory(new FileTxnSnapLog(
                      new File(config.getDataLogDir()),
                      new File(config.getDataDir())));

          // 为集群添加节点
          quorumPeer.setQuorumPeers(config.getServers());

          quorumPeer.setElectionType(config.getElectionAlg());
          quorumPeer.setMyid(config.getServerId());
          quorumPeer.setTickTime(config.getTickTime());
          quorumPeer.setMinSessionTimeout(config.getMinSessionTimeout());
          quorumPeer.setMaxSessionTimeout(config.getMaxSessionTimeout());
          quorumPeer.setInitLimit(config.getInitLimit());
          quorumPeer.setSyncLimit(config.getSyncLimit());
          quorumPeer.setQuorumVerifier(config.getQuorumVerifier());
          quorumPeer.setCnxnFactory(cnxnFactory);
          //zk维护的目录树结构
          quorumPeer.setZKDatabase(new ZKDatabase(quorumPeer.getTxnFactory()));
          quorumPeer.setLearnerType(config.getPeerType());
          quorumPeer.setSyncEnabled(config.getSyncEnabled());
          quorumPeer.setQuorumListenOnAllIPs(config.getQuorumListenOnAllIPs());
          // 以上是quorumPeer加载各个配置

          // 启动
          quorumPeer.start();
          quorumPeer.join();
      } catch (InterruptedException e) {
          // warn, but generally this is ok
          LOG.warn("Quorum Peer interrupted", e);
      }
    }

```

#### 具体启动流程
> 选举算法见。。。

```java

    @Override
    public synchronized void start() {
        // 加载dataDir里面的数据，比如zxid等
        loadDataBase();
        // 启动监听端口线程，用来监听客户端的连接请求
        cnxnFactory.start();
        // 开始选举算法
        startLeaderElection();
        // 启动选举主流程，和选举出来leader之后的处理流程
        super.start();
    }

```
