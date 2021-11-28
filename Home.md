# 1.synchronized（可重入锁）:
	##  synchronied(this)(T.class) 不能锁 String Integer Long
	## 锁升级：偏向锁 自旋锁 重量级锁
	## 优化：粗化，细化
        新建一个类有堆内存里有4块信息：1.markwork(锁信息，gc信息，hashcode)8字节 2.klass pointer 4-8字节 3.内容 4. padding


# 2.volatile:
	## 保证线程可见性
	## 禁止指令重排(单例模式中new 对象）

# 3. cas(compareAndSwap)

# 4.Lock:ReentrantLock(可重入锁）
	## trylock 
	## iockinterupptibly
	## 公平与非公平锁 
# 5.ReadWriteLock(共享锁和排他锁）

# 6.CountDownLauch:到数量后继续（一次）归零后继续执行 
# 7.CyclicBarrier:满人发车（多次） 数量满后继续执行
# 8.Phaser(多层栅栏）
# 9.Semaphore(限流）
	## Semaphore s= new Semaphore(2); 同时运行只能有两个线程
	## Semaphore s= new Semaphore(2，true);第二个参数（公平与不公平）
	## s.acquire();   （获取许可）
	## finally{s.release} （释放）
# 10.Exchanger(交换）
	## Exchange<String> exchanger = new Exchanger<>() 
	## exchange()阻塞，将数据存入共享空间

# 乐观锁(CAS)，悲观锁（synchronized），自旋锁（CAS，synchronized锁升级），读写锁（ReadWriteLock），排他锁，共享锁，分段锁（LongAddr?，?hashmap)

# JVM调优
        ## 101偏向锁  001锁  00轻量级锁 10重量级锁
        默认情况 偏向锁有个延时，默认为4秒
        -xx:BiasedLockingstartupDelay=0
