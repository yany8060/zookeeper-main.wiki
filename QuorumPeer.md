### QuorumPeer的基本设计

![QuorumPeer](http://img.blog.csdn.net/20130902213801484?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQveGhoMTk4Nzgx/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

#### QuorumPeer主要包括四个组件
1. 客户端请求接收器(ServerCnxnFactory)
2. 数据引擎(ZKDatabase)
3. 选举器(Election)
4. 核心功能组件(Leader/Follower/Observer)