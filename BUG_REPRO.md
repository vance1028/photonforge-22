# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

同一测试台任务处理器先运行了一项“最多一次”的校准任务，随后普通任务也只尝试一次，本应在第三次成功的测量被直接记为永久失败。先不要修改目标仓库代码。请按顺序执行两项任务、记录尝试次数，查明前一项配置如何影响后一项；取证过程中代码、测试和配置不得改变。

## 含 Bug 版本

- 仓库：vance1028/photonforge-22
- 仓库地址：https://github.com/vance1028/photonforge-22.git
- parent SHA：2a5fc753b24bb97114e3f1ef08d67df68e327fc0

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-22.git bug-repro
cd bug-repro
git checkout --detach 2a5fc753b24bb97114e3f1ef08d67df68e327fc0
go test ./internal/worker -run ^TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/worker -run ^TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob$ -count=1 -v
=== RUN   TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob
2026/08/20 17:51:11 ERROR case_recordBatch job failed calibration_run_id=short attempts=1 duration=9.564µs error="operation failed after 1 attempts: temporary"
2026/08/20 17:51:11 ERROR case_recordBatch job failed calibration_run_id=long attempts=1 duration=1.426µs error="operation failed after 1 attempts: temporary"
    lifecycle_contract_test.go:33: operation failed after 1 attempts: temporary
--- FAIL: TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob (0.00s)
FAIL
FAIL	photonforge-calibration/internal/worker	0.004s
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
$ go test ./internal/worker -run ^TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob$ -count=1 -v
=== RUN   TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob
2026/08/20 17:56:22 ERROR case_recordBatch job failed calibration_run_id=short attempts=1 duration=1.482194ms error="operation failed after 1 attempts: temporary"
2026/08/20 17:56:22 ERROR case_recordBatch job failed calibration_run_id=long attempts=1 duration=71.06µs error="operation failed after 1 attempts: temporary"
    lifecycle_contract_test.go:33: operation failed after 1 attempts: temporary
--- FAIL: TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob (0.01s)
FAIL
FAIL	photonforge-calibration/internal/worker	0.183s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

只有在同一测试台任务处理器先运行了一项“最多一次”的校准任务，随后普通任务也只尝试一次，本应在第三次成功的测量被直接记为永久失败；先不要修改目标仓库代码得到可复核解释后，诊断才算完成。结论应指出发生错误行为的 Go 文件和符号，以源码调用链、失败请求后的数据库状态和定向复现证明因果关系，而不是复述 TestCalibrationRunAttemptLimitDoesNotAffectTheNextJob 的表面报错；目标仓库代码、测试和配置零改动。
