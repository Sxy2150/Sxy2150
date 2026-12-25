# Sxy2150

西安电子科技大学 电子信息工程专业在读（2028届），目前聚焦嵌入式软件开发与数字信号处理的片上实现，计划申请 2027 年暑期嵌入式软件实习岗位。

## 技能栈

| 领域 | 技术与工具 |
| :--- | :--- |
| **编程语言** | C（主力）、C++（基础）、Python、MATLAB |
| **嵌入式平台** | STM32（Cortex-M4/M7，HAL/LL 库及部分寄存器开发）、FreeRTOS（[选填：学习中/已用于项目]） |
| **常用外设与总线** | ADC、DMA、TIM、UART、SPI、I2C、[选填：CAN / FSMC / USB] |
| **信号处理与仿真** | FIR/IIR 滤波器设计、FFT 频谱分析、CMSIS-DSP、MATLAB 离线建模与定点/浮点验证 |
| **开发与调试工具** | STM32CubeMX、Keil MDK / STM32CubeIDE / CMake + ARM-GCC、Git、ST-Link/J-Link、示波器、逻辑分析仪 |

## 正在做的项目

- **[stm32-signal-spectrum-terminal](https://github.com/Sxy2150/stm32-signal-spectrum-terminal)** — `进行中`  
  基于 STM32 的信号采集与频谱分析终端。采用 TIM 触发 ADC + DMA 双缓冲实现连续无丢点采集，片上运行 CMSIS-DSP 实时 FFT 与加窗处理，并通过 MATLAB/Python 脚本完成采样与频谱精度闭环校验。
  - 技术栈：`STM32` `C` `DMA` `CMSIS-DSP` `MATLAB` `Python`

- **[project-name-2](https://github.com/Sxy2150/project-name-2)** — `计划中 / 可替换为课程设计或竞赛项目`  
  [一句话说明项目核心功能、所解决的问题以及用到的硬件或协议，如：基于 FreeRTOS 的多传感器采集与串口/CAN 通信节点。]
  - 技术栈：`C` `STM32` `[协议/外设占位]`

## 近期关注方向

- STM32 片上信号采集链路优化（DMA 双缓冲、内存对齐、Cache 一致性）
- RTOS 任务调度、中断响应延迟测量与基础驱动分层设计
- 结合示波器与脚本工具建立可复现的嵌入式测试流程

## 联系方式

- Email: `[your_name@example.com]`
- GitHub: `https://github.com/Sxy2150`
- Blog / Notes: `[可选：个人博客或技术笔记链接，无则删除此行]`
- Location: 西安, 中国
