#### org.apache.zookeeper.server.quorum.QuorumPeer

> QuorumPeer: This class manages the quorum protocol. There are three states this server
     
> QuorumPeer states: Leader election, Follower, Leader

```java

    synchronized public void startLeaderElection() {
    	try {
    	    // 初始投票内容
            // myid => ZooKeeper Server中的myid值，初始为本机器的id
            // getLastLoggedZxid() => 最大事务zxid，初始为本机器的lastProcessedZxid
            // getCurrentEpoch() => peerEpoch值，由上述的lastProcessedZxid的高32得到
    		currentVote = new Vote(myid, getLastLoggedZxid(), getCurrentEpoch());
    	} catch(IOException e) {
    		RuntimeException re = new RuntimeException(e.getMessage());
    		re.setStackTrace(e.getStackTrace());
    		throw re;
    	}

    	// 获取本机的ip和端口
        for (QuorumServer p : getView().values()) {
            if (p.id == myid) {
                myQuorumAddr = p.addr;
                break;
            }
        }
        if (myQuorumAddr == null) {
            throw new RuntimeException("My id " + myid + " not in the peer list");
        }
        if (electionType == 0) {
            try {
                udpSocket = new DatagramSocket(myQuorumAddr.getPort());
                responder = new ResponderThread();
                responder.start();
            } catch (SocketException e) {
                throw new RuntimeException(e);
            }
        }
        // 默认创建 FastLeaderElection 进行选举
        this.electionAlg = createElectionAlgorithm(electionType);
    }

```

QuorumCnxManager:初始化QuorumCnxManager，管理选举中和其他server的交互，选举时监听在专门的electionAddr上

***

#### org.apache.zookeeper.server.quorum.FastLeaderElection
> FastLeaderElection : Implementation of leader election using TCP. It uses an object of the class QuorumCnxManager to manage connections.
      
#####  FastLeaderElection内部类：
* Notification
* ToSend
* Messenger
  * WorkerReceiver extends ZooKeeperThread 
  * WorkerSender extends ZooKeeperThread  
      
FastLeaderElection继承Election实例化如下两个方法

```java

    /**
     * 开始新的一轮Leader选举。当QuorumPeer修改状态为LOOKING时,这个方法被调用。
     * 它向所有的节点进行广播
     * 详细过程见代码注释
     * @return
     * @throws InterruptedException
     */
    @Override
    public Vote lookForLeader() throws InterruptedException {
        return null;
    }

    @Override
    public void shutdown() {

    }

```


#### 其他节点的投票和本身的投票比较
We return true if one of the following three cases hold:

1. New epoch is higher
2. New epoch is the same as current epoch, but new zxid is higher
3. New epoch is the same as current epoch, new zxid is the same as current zxid, but server id is higher.

```java
return ((newEpoch > curEpoch) || 
                ((newEpoch == curEpoch) &&
                ((newZxid > curZxid) || ((newZxid == curZxid) && (newId > curId)))));

```