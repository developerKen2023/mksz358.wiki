Welcome to the mksz358 wiki!

一些Gateway、普通服务(user-center, content-center)与sentinel的notes:

> gateway服务若整合sentinel，没有“集群”的概念，因此不需要设置集群，只有机器列表，没有“集群流控”
![image](https://user-images.githubusercontent.com/128731954/228300768-3d0fa08d-48ff-4acc-b1b4-cc268bd27329.png)


> 普通的services整合sentinel，有集群的概念
![image](https://user-images.githubusercontent.com/128731954/228300472-134bcba0-7ea1-4414-95c0-cf3d99e5f3ba.png)

> 因此对于gateway整合sentinel，不需要设置集群。gateway针对的是整个普通服务(user-center, content-center)，因此规则没有集群。

> 而对于普通服务(user-center, content-center)，是可以设置集群的。
