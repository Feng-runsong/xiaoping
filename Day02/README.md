# Day 02 | ROS 2、Gazebo 与视觉环境

学习日期：2026-12-24

## 学习资料

- [12 页图文学习笔记与问题排查 PDF](./A+B1_Day02_学习笔记与问题排查.pdf)
- [考核工程源码（22 个已跟踪文件，含 LICENSE 与 NOTICE）](./Day02_training_ws_source.zip)

## 实操成果

- Ubuntu 24.04 / ROS 2 Jazzy：验证 C++ talker 与 Python listener 的发布订阅通信（1 Hz）。
- 安装 Gazebo Harmonic，原始工程 3 个功能包编译成功，运行训练场景。
- 验证 RGB-D 图像、相机内参、雷达话题和传感器开关。
- 相机分辨率 640×360；RGB、深度、内参录包频率约 15 Hz。
- 解决 NVIDIA RTX 5060 闭源驱动初始化失败问题，切换至 580-open，恢复独显渲染。
- APT 镜像下载报错 616：重试下载后使用已缓存软件包安装。
- 录包 26.53 秒，共 1195 条消息，613.2 MiB；录包文件保留在本地。
- 原始工程本地 Git 提交：`70307ef`。

## 后续

ROS 2 CLI 的低帧率读数原因待进一步验证；Gazebo 原生输出与录包实测约 15 Hz。独立复现尚未核验，本日自测跳过。

下一步：Day 03，C++ 与 ROS 2 节点开发。

源码压缩包仅包含已跟踪文件，不包含 build、install、log、录包数据或本地 Git 配置。
