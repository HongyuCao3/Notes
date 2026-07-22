# Cowork 挂载卷上的 git 锁问题

## 现象

在 Claude Cowork（云会话 + 设备桥接挂载卷）里对本地仓库执行 git 操作时，反复出现：

```
fatal: Unable to create '.git/index.lock': File exists.
warning: unable to unlink '.git/objects/xx/tmp_obj_xxx': Operation not permitted
```

## 机制

挂载卷对会话侧禁止 unlink/删除。git 的每次写操作（commit、add，甚至 status 的机会性 index 刷新）结束时要删除自己的锁文件与临时对象——删除失败，锁滞留，阻塞下一次 git 操作。锁不是别的进程持有的，是上一次操作的尸体。

## 处置

- 判断锁是否陈旧：`stat -c '%y' .git/index.lock`，早于最后一次 git 操作数分钟即为陈旧。
- 挂载卷上 rm 不可用，用 mv 移入 `_to_delete/`：`mv .git/index.lock _to_delete/index.lock.$(date +%s).stale`
- 同样需要移走的：HEAD.lock、objects/maintenance.lock、objects/*/tmp_obj_*。
- 每次在会话里 commit 之后立即做一轮锁清理，否则下一次操作必然失败。
- 风险提示：绝不同时开两个对同一仓库做 git 写操作的会话——2026-07-21 的论文版本回退事故即由此引发（见 Research Workflow/Utils/版本回退取证 SOP）。重要提交尽量在本机终端做。
