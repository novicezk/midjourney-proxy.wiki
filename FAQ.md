### 1. 调用VARIATION、REROLL无法获取结果
检查是否开启了remix模式，需要关闭

### 2. 启动报错 connect time out
设置mj.proxy.host和mj.proxy.port，比如代理地址为127.0.0.1:21882，则需要配置
```yml
mj:
  proxy:
    host: 127.0.0.1
    port: 21882
```
### 3. 任务完成后，接口回调失败
检查回调地址是否能在容器中调通，容器中的宿主机IP通常为172.17.0.1

### 4. 任务经常超时
- 频道中消息处于 `Waiting to start`，可能等待时间较长，可适当修改 mj.queue.timeout-minutes，默认5分钟超时
- 查看服务后台日志，是否已打印Midjourney Bot执行完成的日志，打印了但task未完成的情况，请附带相关日志文件提issue

