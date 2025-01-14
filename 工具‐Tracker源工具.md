# 作用
某类神秘软件需要的tracker支持订阅，但通常只能订阅一个地址，所以需要多个地址，通过脚本合并成一个地址，然后订阅。

# 如何使用？
1. 下载对应版本的软件
2. 修改`config.json`中的配置，标记为`【必须改】`的代表你必须要调整，详细说明可以看配置中的注释

# 命令
| 命令 | 用途 | 示例 |
|---------|---------|---------|
| combineToQt | 合并tracker地址后自动替换到qt配置中 | win： .\combineAllTracker.exe combineToQt <br/> docker: ./combineAllTracker combineToQt |
| combineOnly | 执行后直接返回合并结果，用于自己构造脚本 | win： .\combineAllTracker.exe combineOnly <br/> docker: ./combineAllTracker combineOnly <br> 其他参数参考: <br/> ./combineAllTracker combineOnly -t console <br/> ./combineAllTracker combineOnly -t txt -o ./allTracker.txt |