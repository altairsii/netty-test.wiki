## 服务端启动流程
服务启动（ServerBootstrap）-->设置线程组（group）-->设置工厂产生类型（channel）-->设置参数（option）-->顺序绑定Handler（childHandler）-->绑定端口（bind）-->得到ChannelFuture，通过sync阻塞监听

## 服务端监听流程
bind-->初始化并注册（initAndRegister）-->获取channel并初始化-->通过线程组注册（group().register(channel)）-->MultithreadEventLoopGroup.next().register(channel, promise)-->AbstractChannel#AbstractUnsafe.register提交线程组执行注册操作
-->线程组执行Unsafe.register0(ChannelPromise promise)进行实际注册操作。

## Fork/Join
java7提供用于并行执行任务的框架，将一个大任务分隔为小任务交由任务队列执行。最后将结果整合为大任务的结果。
Fork 分割任务
Join 合并结果
ForkJoinTask  子类：
RecursiveAction 处理无返回结果任务
RecursiveTask 处理有返回结果任务

ForkJoinPool 执行分割后的任务。任务被分割后放入双端队列头部，每次执行是从头部取出任务执行（栈）

## 工作窃取算法
并行任务中，本线程无工作时可以为其他任务队列服务，从其他任务队列尾部取出任务执行。

ForkJoinPool由ForkJoinTask数组（存放任务）和ForkJoinWorkerThread数组（执行任务）组成。

## 接收数据流程
端口接收到数据-->调用绑定的管道（DefaultChannelPipeline）-->取出当前HeadContext-->取出AbstractChannelhandlerContest-->(如果实现ReferenceCountutil,调用touch())-->AbstractChannelhandlerContest.invoker()获取执行器-->invoker.invokerChannelRead-->ChannelHandlerInvoker.invokerChannelReadNow-->AbstractChannelhandlerContest.handler()获取绑定的handler-->handler.channelRead读取数据
Handler绑定后按照绑定顺序执行，由于Fork/Join的存在，每个子任务线程只执行一个handler