## 使用前提
项目比较大，需要将每个庞大业务逻辑抽象成一个具体的adapter。例如播放器有操作面板，弹幕面板……，这些都会抽象成不同的adapter，event事件会传递到各个adapter进行相关操作处理。

## 思路类似
这种实现方法与EventBus有点相同，只不过这里是采取双向链表形式，通过注册监听事件达到不同adapter只会接收到自己注册的事件。

## 实现的关键
关键在PlayerAdapterFactory类构建链表，EventCenter保存注册的监听事件。
