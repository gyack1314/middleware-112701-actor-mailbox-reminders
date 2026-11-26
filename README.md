# 虚拟 Actor 邮箱的唤醒、等待与检查点接管

actor 是稳定业务名，epoch 是实例执行代次。seq 是 Actor 普通邮箱分配的递增位置。wait 指这次业务动作可接收的具体外部等待身份。checkpoint 是宿主展示的持久边界。 passivate 表示旧代已经持久封住该检查点并交还执行权。普通消息和提醒共享 Actor 单一邮箱次序；同秒以到达顺序为依据。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **start**　actor/epoch 请求激活。
- **ready**　actor/epoch 与 checkpoint，表示实例验证了恢复点。 zero 表示空 Actor 的初态。
- **send**　actor/seq/body。
- **claim**　actor/epoch/seq 开始执行普通命令或已入邮箱的提醒。
- **suspend**　actor/epoch/seq/wait/checkpoint。
- **reply**　actor/wait/value，指定原外部调用。
- **commit**　actor/epoch/seq/checkpoint/state。
- **passivate**　actor/epoch/checkpoint，证明不再提交本旧代。
- **timer**　actor/id/due/body 新提醒。
- **cancel**　actor/id 停掉提醒。
- **tick**　推进秒点。
- **restart**　运行时重启。
- **inspect**　查询 actor。

## 示例

- wake-transfers-continuation-not-the-command.jsonl
- timer-cancel-cannot-retroactively-remove-claim.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
