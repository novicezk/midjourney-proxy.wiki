## Midjourney Proxy Wiki

## 常见问题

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
- 检查discord频道中，消息上方是否有 `原始消息已被删除`，这种情况通常为触发了图片审核，仅用户可见。使用机器人获取不到
- 频道中消息处于 `Waiting to start`，可能等待时间较长，可适当修改 mj.queue.timeout-minutes，默认5分钟超时