镇店之宝

目录概览：

1. MySQL
1.1 mysql 架构
1.1.1 server层
1.1.2 存储引擎
1.1.3 sql的执行过程
1.2 mysql日志
1.2.1 mysql日志介绍
1.2.2 数据更新过程
1.3 mysql的mvcc
1.3.1 快照读和当前读
1.3.2 mvcc原理
1.4 mysql 索引
1.4.1 索引介绍
1.4.2 普通索引和唯一索引
1.4.3 联合索引
1.4.4 优化器与索引
1.4.5 其他索引知识点
1.5 mysql语法分析及优化
1.5.1 count(*)
1.5.2 order by
1.5.3 join
1.5.4 sql的优化
1.6执行计划和慢查询日志
1.6.1 执行计划
1.6.2 慢查询日志
1.7主从备份
1.7.1主从备份原理
1.7.2 主从备份延迟
1.7.3 主从备份配置
1.8 分布式事务
1.8.1 XA分布式事务
1.8.2 TCC分布式事务
2. javase
2.1 集合
2.1.1泛型
2.1.2 集合迭代器
2.1.3 扩容
2.1.4各个集合的简单介绍
2.3 nio
2.4 java8 新特性
2.5 其他
3 jvm
3.1 运行时数据区域
3.1.1 程序计数器
3.1.2 java虚拟机栈
3.1.3 本地方法栈
3.1.4 java堆区
3.1.5 方法区
3.1.6 运行时常量池
3.2 对象
3.2.1 对象的创建
3.2.2 对象的内存
3.2.3 对象的访问定位
3.3 垃圾收集器
3.3.1 垃圾收集器算法
3.3.2 回收方法区
3.3.3 分代收集
3.4 垃圾收集算法
3.4.1 标记-清除算法
3.4.2 清除-复制算法
3.4.3 标记-整理算法
3.4.4 分代收集算法
3.4.5 各版本jdk垃圾收集器一览
3.4.6 jdk11 垃圾收集器——ZGC
3.5 类加载机制
3.5.1 类的生命周期
3.5.2 加载
3.5.3 验证
3.5.4 准备
3.5.5 解析
3.5.6 初始化
3.5.7 类加载器
3.6 引用类型
3.6.1 强引用(StrongReference)
3.6.2 软引用(SoftReference)
3.6.3 弱引用(WeakReference)
3.6.4 虚引用(PhantomReference)
4. 并发
4.1 基本概念
4.1.1同步和异步
4.1.2 并发和并行
4.1.3 临界区
4.1.4 阻塞
4.1.5 死锁\饥饿\活锁
4.1.6 并发级别
4.1.7 并行的两个定理
4.2 Java中的并行基础
4.2.3 volatile关键字和程序的原子性，可见性，有序性
4.2.4 线程的相关操作
4.2.5 线程组
4.2.6 守护线程
4.2.7 线程优先级
4.3 多线程编程
java线程锁的分类与实现
synchronized
Lock
ReentrantLock
Semaphore(信号量)
ReadWriteLock
闭锁和栅栏
cas
cas(乐观锁实现)
并发下集合类
线程池
3. netty
netty类介绍
4. redis
redis结构
5. zookeeper
5.1 ZK介绍
5.2 ZNode
5.3 ZK指令
5.3 ZK配置文件
5.4 ZK机制
5.4.1 Zookeeper工作原理
5.4.2 ZK选主流程
5.4.3 Broadcast(广播)
5.5 ZK面试问题
6. dubbo
7. mycat
8. sentinel
9. rabbitMQ
1. rabbitMQ简介
2. rabbitMQ成员角色
3. springboot+rabbitMQ使用案例
3.1 简单消息队列
3.2 推模式和拉模式
3.3 direct exchange 直连交换机
fanout exchange 扇型交换机
主题交换机 Topic
4. rabbitMQ 进阶和 springboot 配置
4.1 持久化
TTL
在队列上设置消息过期时间
通过MessagePostProcessor设置消息过期时间
优先级
死信队列
生产者确认机制
消费者确认机制
事务
消息分发
消息的顺序性
重复消费等问题
备胎机
rabbitMQ 进阶
存储机制
队列的结构
联邦机
监控数据
spring
spring cloud
linux&docker
框架
工具
idea
git
常用指令
git subtree
maven
常用命令
gradle
不常见问题汇总
作者有话说