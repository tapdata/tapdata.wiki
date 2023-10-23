本仓库管理：Sam(ply0011), Jackin(), Berry(xbsura)

## PR审核机制（仓库管理）

日常审核时间：
  - 上午10点
  - 下午2点

紧急PR，则在创建PR完成后，可以立即通知管理员进行审核

## 创建PR（开发人员）

以下是创建PR的常规步骤

1. 将被合并的分支，在本地反向合并到你的分支，并解决所有冲突，PR如果有冲突，直接不予合并
例如
  - 个人功能分支: feat-vx.x.x-test
  - 开发主干分支: develop
  在本地，将远程最新的develop分支合并到feat-vx.x.x-test分支，此时在本地解决所有冲突
2. 创建PR，并确保选择的分支正确
3. 等待自动化检查运行完成，如没有通过，则需要进入失败项的detail中，查看原因并修复，自动化未通过的PR，不会进入人工审核阶段
4. 按照上述审核机制说明，可以自行安排时间，检查PR是否有review comment，并及时处理

## Review检查列表
1. 异常处理规范(参考[规范说明](https://tapdata.feishu.cn/wiki/wikcnyENplpcmemPktDIJWumwle))
2. 异常码(参考[异常码使用说明](https://tapdata.feishu.cn/wiki/wikcnSbxg8zGnpPAr69D8lFPvgg))
3. 新代码测试用例覆盖超过80%
4. 新代码重复率小于3%