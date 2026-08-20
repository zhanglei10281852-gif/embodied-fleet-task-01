# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

快充额度库临时不可用时，预留接口却返回了“额度耗尽”，调度台因此把系统故障当成正常容量不足。请修复这条错误链，真正没有额度时仍应保留业务拒绝。改动收敛在额度预留的生产实现，测试文件不要动，验证也不能靠跳过或放宽错误断言通过。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/embodied-fleet-task-01
- 仓库地址：https://github.com/zhanglei10281852-gif/embodied-fleet-task-01.git
- parent SHA：3a9a38f4de4fe675e7bafcb3aeaa4ca7488fff68

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/embodied-fleet-task-01.git bug-repro
cd bug-repro
git checkout --detach 3a9a38f4de4fe675e7bafcb3aeaa4ca7488fff68
go test ./internal/quota -run ^TestQuota_StorageFailureIsReturnedToCaller$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/quota -run ^TestQuota_StorageFailureIsReturnedToCaller$ -count=1
--- FAIL: TestQuota_StorageFailureIsReturnedToCaller (0.01s)
    quota_test.go:310: expected storage error, got result &{QuotaID: QuotaType:fast_charge Available:0 Reserved:0 Status:exhausted WaitEstimate:0s Rejected:true Message:quota fast_charge exhausted: available 0, requested 10}
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/quota	0.008s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/quota -run ^TestQuota_StorageFailureIsReturnedToCaller$ -count=1
--- FAIL: TestQuota_StorageFailureIsReturnedToCaller (0.20s)
    quota_test.go:310: expected storage error, got result &{QuotaID: QuotaType:fast_charge Available:0 Reserved:0 Status:exhausted WaitEstimate:0s Rejected:true Message:quota fast_charge exhausted: available 0, requested 10}
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/quota	0.422s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

额度存储不可用时，预留调用必须返回可识别的存储错误且不产生“额度耗尽”业务结果；容量真正不足时仍按原契约正常拒绝。定向测试须由修复前失败变为修复后通过，额度包及全量回归无异常，测试源码和错误断言保持原样。
