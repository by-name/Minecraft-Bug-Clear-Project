# Beta1.1_02 读 Beta1.2 存档崩溃

Beta 1.1_02 加载被 Beta 1.2 保存过的世界时可能崩溃（NPE/ClassCast），因 1.2 改动 NBT/区块语义而 1.1_02 无向下兼容。

- 触发版本: Beta 1.1_02
- 影响版本: Beta 1.1_02
- 修复版本: Beta 1.2 加入加载新版存档不崩
- 平台: 全平台
- 复现: 用 Beta1.2 存世界→丢进 1.1_02 打开
- Mojira: 历史不提
- 标签: legacy,crash,world,version
