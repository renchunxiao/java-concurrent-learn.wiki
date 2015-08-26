### CountDownLatch

> 一个同步辅助类，在完成一组正在其他线程中执行的操作之前，它允许一个或多个线程一直等待。

> 用给定的计数初始化 CountDownLatch。由于调用了 countDown() 方法，所以在当前计数到达零之前，await 方法会一直受阻塞。之后，会释放所有等待的线程，await 的所有后续调用都将立即返回。这种现象只出现一次——计数无法被重置。如果需要重置计数，请考虑使用 CyclicBarrier。

> CountDownLatch 是一个通用同步工具，它有很多用途。将计数 1 初始化的 CountDownLatch 用作一个简单的开/关锁存器，或入口：在通过调用 countDown() 的线程打开入口前，所有调用 await 的线程都一直在入口处等待。用 N 初始化的 CountDownLatch 可以使一个线程在 N 个线程完成某项操作之前一直等待，或者使其在某项操作完成 N 次之前一直等待。

> CountDownLatch 的一个有用特性是，它不要求调用 countDown 方法的线程等到计数到达零时才继续，而在所有线程都能通过之前，它只是阻止任何线程继续通过一个 await。

[CountDownLatchDemo](https://github.com/renchunxiao/java-concurrent-learn/blob/master/src/main/java/com/rcx/concurrent/latch/CountDownLatchDemo.java)

### CyclicBarrier

> 一个同步辅助类，它允许一组线程互相等待，直到到达某个公共屏障点 (common barrier point)。在涉及一组固定大小的线程的程序中，这些线程必须不时地互相等待，此时 CyclicBarrier 很有用。因为该 barrier 在释放等待线程后可以重用，所以称它为循环 的 barrier。

> CyclicBarrier 支持一个可选的 Runnable 命令，在一组线程中的最后一个线程到达之后（但在释放所有线程之前），该命令只在每个屏障点运行一次。若在继续所有参与线程之前更新共享状态，此屏障操作 很有用。

[CyclicBarrierDemo](https://github.com/renchunxiao/java-concurrent-learn/blob/master/src/main/java/com/rcx/concurrent/barrier/CyclicBarrierDemo.java)

### Semaphore

> 一个计数信号量。从概念上讲，信号量维护了一个许可集。如有必要，在许可可用前会阻塞每一个 acquire()，然后再获取该许可。每个 release() 添加一个许可，从而可能释放一个正在阻塞的获取者。但是，不使用实际的许可对象，Semaphore 只对可用许可的号码进行计数，并采取相应的行动。

> Semaphore 通常用于限制可以访问某些资源（物理或逻辑的）的线程数目。

[模拟阻塞容器 Demo](https://github.com/renchunxiao/java-concurrent-learn/blob/master/src/main/java/com/rcx/concurrent/semaphore/BounderHashSet.java)

[模拟资源池 Demo](https://github.com/renchunxiao/java-concurrent-learn/blob/master/src/main/java/com/rcx/concurrent/semaphore/Pool.java)