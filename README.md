# PID 调试实验室 · PID Tuning Lab

**[打开在线演示 · Launch demo](https://jenkin666.github.io/pid-tuning-lab/)**  ·  [中文](#中文)  ·  [English](#english)  ·  [离线文件 · Offline HTML](./PID调试实验室.html)

## 中文

为什么把积分时间从 6 秒调到 10 秒，水箱液位反而更早稳定？在浏览器里固定一条响应曲线，每次只改一个参数，就能对照液位和阀门指令的变化。

### 第一次实验：比较两条液位曲线

1. [打开实验室](https://jenkin666.github.io/pid-tuning-lab/)，保持默认的**水箱液位**和**即时预览**。第 4 秒，设定值从 35% 跳到 65%。
2. 点击**固定对比**，用紫色虚线保留原来的响应。保持 `Kp = 2`、微分关闭，把积分时间 `Ti` 从 `6 s` 改为 `10 s`，按回车。
3. 看上图的蓝色液位曲线（PV）超过橙色目标线（SP）多远，再看下图的阀门开度指令（MV）。点击**导出 CSV**，可同时保存当前曲线和对比曲线的数据。

| 积分时间 Ti | 超调量 | 上升时间 | 调节时间 |
| --- | ---: | ---: | ---: |
| 6 s（默认） | 15.1% | 5.5 s | 29.9 s |
| 10 s | 2.9% | 5.9 s | 28.5 s |

在这次仿真中，增大 Ti 减弱了积分作用。液位上升慢了 0.4 秒，但超调更小，最终提前 1.4 秒稳定在目标附近。试着把 Ti 改成 3 秒，先预测蓝线的峰值会怎样变化。

### 继续练习

**分步练习**有六关，每关给出目标、提示和达标反馈。**自由调试**可切换手动与自动控制，动态运行时可施加负载扰动。点击**查看 P、I、D 分量**，可逐时刻检查控制器的输出。

| 被控对象 | 练习主题 | 观察重点 |
| --- | --- | --- |
| 水箱液位 | 纯比例、积分消差、积分饱和 | 液位还差多少？阀门全开后何时开始回关？ |
| 换热器温度 | 微分制动 | 温度接近目标时，蒸汽阀是否提前关小？ |
| 管道流量 | 负载扰动、测量噪声 | 流量多久恢复？测量噪声会让阀门频繁动作吗？ |

**离线使用**　打开 [PID调试实验室.html](./PID调试实验室.html)，点击 GitHub 文件页的 **Download raw file**，再用浏览器打开下载的 HTML。只需这一个文件，无需安装或启动服务器。

> 仿真采用简化的过程模型，采样周期为 50 ms。示例参数仅供教学，请勿直接用于现场设备。

## English

Why does the tank level settle sooner when you increase the integral time from 6 to 10 seconds? Pin the original response, change one setting, and compare the liquid level and valve command on the same time axis. The simulator runs in your browser. Its controls are in Chinese, with the relevant labels shown below.

### First experiment: compare two tank responses

1. [Launch the lab](https://jenkin666.github.io/pid-tuning-lab/) and keep the default tank model (**水箱液位**) in preview mode (**即时预览**). At 4 seconds, the setpoint steps from 35% to 65%.
2. Select **固定对比** to pin the baseline as dashed purple traces. Leave `Kp = 2` and derivative action off. Change the integral time `Ti` from `6 s` to `10 s` and press Enter.
3. Compare the blue process value (PV) with the orange setpoint (SP) in the upper plot. Check the valve command (MV) below. Select **导出 CSV** to save both the current and reference traces.

| Integral time Ti | Overshoot | Rise time | Settling time |
| --- | ---: | ---: | ---: |
| 6 s (default) | 15.1% | 5.5 s | 29.9 s |
| 10 s | 2.9% | 5.9 s | 28.5 s |

In this simulation, a longer Ti weakens integral action. The level takes 0.4 seconds longer to rise, but it overshoots less and settles 1.4 seconds sooner. Predict what will happen to the peak before trying `Ti = 3 s`.

### Explore the six lessons

Select **分步练习** for guided exercises with targets, hints, and feedback. In **自由调试** you can switch between manual and automatic control, start a live run (**动态运行**), and apply a load disturbance. Select **查看 P、I、D 分量** to inspect the individual controller terms at any sample.

| Process | Lessons | What to watch |
| --- | --- | --- |
| Tank level · 水箱液位 | Proportional control, integral action, windup | How much offset remains? When does the valve start closing after saturation? |
| Heat exchanger temperature · 换热器温度 | Derivative action | Does the steam valve start closing before the temperature reaches its target? |
| Pipe flow · 管道流量 | Load disturbances, measurement noise | How quickly does flow recover? Does noise cause excessive valve movement? |

**Offline use**　Open [PID调试实验室.html](./PID调试实验室.html), select **Download raw file** on GitHub, then open the downloaded HTML in a browser. This single file contains the entire simulator. No installation or server is required.

> The lab uses simplified process models and a 50 ms sample interval. The example settings are for training only. Do not apply them directly to plant equipment.
