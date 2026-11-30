
## 2025-11 技术债处置(本轮)

### 已修复
1. **快照体积缩减(混合 fmt v5)**:初版假设"paf hit buffers 在轮边界全死"被对抗性回归**证伪**——
   final-overlap 的 `update_overlaps` 会把新鲜候选与 paf 里**上一轮 EC 存留的 hits** 做双指针 join
   (is_match/strong/without_large_indel/exact 判定全依赖它),即末轮 EC 的 overlap 产出是 ff 的活输入。
   证据链:全丢 buffers 时 [3]轮内 kill 续跑 bit-exact 但 [4]ff kill/[5]gap kill 全 DIFF。
   修正认知:
   - 真实 EC worker 在 ecovlp.cpp(`cal_ec_multiple`),`push_ne_ovlp` **每轮无条件**重写 paf(非仅末轮)
   - 非末轮 buffers 确为死状态(下轮 `paf->length=0` 重写;[3] 实证)
   - 末轮 buffers 为活状态(ff 的 join 输入),**必须快照**
   - flags(is_fully_corrected/is_abnormal)跨阶段活(ff 不清、graph 消费),必须快照
   故 fmt v5 = 混合:非末轮快照只存 flags(~2B/read),末轮保留完整 hits。
   三轮默认下省 2/3 的 paf 快照 IO(DYL003 规模 ~65GB)。合成回归 [3][4][5][6] 全绿。
2. **同前缀并发防护**:`<prefix>.ckpt.lock` flock(内核级,进程任意死亡自动释放,无 stale 问题);
   冲突时拒绝启动并提示。无锁文件系统(部分 NFS)降级为警告。

### 遗留/有意不修
- **内存 +23GB**:快照写本来就是流式(fwrite 直写,无内存拷贝),+23GB 主嫌疑是 glibc 多 arena 碎片
  (WAL 回放期 free/realloc 模式与全新计算不同)。修复需深挖分配模式,成本/收益不划算;
  缓解:大内存机器直接接受,紧张场景可试 `MALLOC_ARENA_MAX=1`(未实测,可能损性能)。
- **`-i` 语义耦合**:`-i` 会使 `ha_ckpt_on()` 为假——checkpoint 全禁(无快照/WAL/锁)。
  与"忽略旧状态但仍需保护本轮"的理想语义有差距,未动(改动牵涉 WAL 复扫混流问题)。

### 测试套件语义变化注意
`test_ckpt/ckpt_mp_test.sh` 的 MP1/MP3 用例设计于"同前缀并发共享 WAL"的旧世界;
flock 防护上线后,并发第二进程的正确行为变为**拒绝启动**(v5_regress [6] 已覆盖新语义)。
mp 脚本未同步改写,直接跑会在 MP1 误报——勿据此判 regression。
