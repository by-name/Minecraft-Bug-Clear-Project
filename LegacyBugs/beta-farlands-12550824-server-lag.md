# Beta 边境之地 12550824 卡服

坐标 X/Z≈±12550824 触发 Perlin 噪声 32 位整数溢出，生成边境之地地形，沙漠/沙砾实体拖垮服务端，全服卡顿，服主反复重启。

- 触发版本: Infdev 20100327
- 影响版本: Infdev 20100327 ~ Beta 1.7.3
- 修复版本: Beta 1.8 Pre-release 修掉 X/Z 边境之地
- 平台: 全平台（多人服务端尤甚）
- 复现: 传送至 X/Z≈12550824
- Mojira: 历史不提
- 标签: legacy,crash,world,terrain,server
