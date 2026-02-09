# learn-java-memory-model
> 学习java内存模型

## 程序计数器
- 每个线程都有自己单独的程序计数器，记录当前线程执行到哪段代码

## 方法区（元空间）
- 所有线程共享方法区，记录常量、静态变量、和类元信息

## 栈
- 每个线程都有自己单独的栈内存。线程运行时，每调用一个方法，就会在当前线程对应的栈内存中入栈一个栈帧，栈帧中存放这个的局部变量表、操作数栈、动态链接、方法出口。线程执行玩一个方法后，这个方法对应的栈帧会出栈
- 局部变量表: 逻辑上是一个数组，下标从0开始，存储方法中的局部变量
- 操作数栈: 临时存放计算中间结果
- 动态链接: 运行期把代码中符号翻译成真实内存地址
- 方法出口: 方法执行完后要返回到方法调用这的哪段代码

## 堆
- 所有线程共享一个堆内存。引用类型实例对象存储在堆内存中
![堆内存模型图](https://edrawcloudpubliccn.oss-cn-shenzhen.aliyuncs.com/viewer/self/38637691/share/2026-2-9/1770648429/main.svg)
- 年轻代:老年代=1:2
- Edge:S0:S1=8:1:1
- minor GC:年轻代
- Full GC:年轻代、老年代、方法区
- GC发生时会出发STW

## 内存参数设置
- Xss: 设置栈大小
- XX:MetaspaceSize: 元空间初始值
- XX:MaxMetaspaceSize: 元空间最大值
- Xms: 堆初始值
- Xmx: 堆最大值
- Xmn: 堆中年轻代大小
- 示例: java -Xms2048M -Xmx2048M -Xmn1024M -Xss512K -XX:MetaspaceSize=256M -XX:MaxMetaspaceSize=256M -jar xxx.jar
> 注意: 一般将元空间初始值与元空间最大值设置为一样的值；堆初始值与最大值也设置为一样的值。为了避免运行期动态扩容，动态扩容会出发Full GC以及STW

## 内存问题
- OutOfMemory: 堆内存不够
- StackOverFlow: 栈内存不够