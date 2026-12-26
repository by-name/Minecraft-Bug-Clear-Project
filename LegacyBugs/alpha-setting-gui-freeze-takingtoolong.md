# Alpha-改设置GUI冻结TAKINGTOOLONG

在 Alpha a1.0.4 等远古版本中，修改设置（渲染距离/分辨率/全屏）时 GUI 停止渲染较长时间，并出现 'Taking too long...'（Notch 原拼写 YOUR TAKING TOO LONG）提示。

- 触发版本: Alpha a1.0.4
- 影响版本: Alpha a1.0.4 等
- 修复版本: Alpha 1.2.2 拉长登录超时提示
- 平台: 全平台
- 复现: 改设置→区块/纹理/显示模式同步重建→渲染线程阻塞
- Mojira: 历史不提
- 标签: legacy,crash,gui,freeze
