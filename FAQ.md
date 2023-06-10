### 1. 调用VARIATION无法获取结果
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
- 如果采用bot-wss模式，无法接收错误和原始消息被删除的消息，如果发生该情况，只能等超时处理

### 5. user-wss模式和bot-wss模式的区别
- bot-wss无法接收错误和原始消息被删除的消息，无法获取图片变换进度
- user-wss模式可能会增加账号风险（不确定），支持完善的功能
- bot-wss需要添加自定义机器人，user-wss不需要
- 默认user-wss，如果只是个人使用，可改为bot-wss
