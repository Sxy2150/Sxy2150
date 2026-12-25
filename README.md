<div align="center">

# Hi, I'm Sxy2150

**Embedded Software & Digital Signal Processing · Xidian University (Class of 2028)**

[![DSPForge Live Demo](https://img.shields.io/badge/Live_Demo-DSPForge-22d3ee?style=flat-square&logo=githubpages&logoColor=white)](https://sxy2150.github.io/DSPForge/)
[![GitHub](https://img.shields.io/badge/GitHub-Sxy2150-181717?style=flat-square&logo=github)](https://github.com/Sxy2150)
[![Location](https://img.shields.io/badge/Location-Xi'an,_China-334155?style=flat-square)]()

</div>

---

西安电子科技大学 电子信息工程专业在读（2028 届），专注于**嵌入式软件开发**、**数字信号处理（DSP）片上实现**与**硬件调试上位机工具链**，计划申请 2027 年暑期嵌入式软件实习岗位。

## Featured Projects

### [DSPForge](https://github.com/Sxy2150/DSPForge) · [Live Demo ↗](https://sxy2150.github.io/DSPForge/)
> Browser-native Oscilloscope, Real-time FFT Spectrum Analyzer & Production Filter Code Generator.

<p align="center">
  <a href="https://sxy2150.github.io/DSPForge/">
    <img src="https://raw.githubusercontent.com/Sxy2150/DSPForge/main/docs/assets/demo.gif" alt="DSPForge Live Demo" width="88%" />
  </a>
</p>

- **零安装浏览器端示波器**：基于 Canvas2D Min-Max 像素列降采样与 Web Worker 异步计算，百万点缩放 60FPS 不丢毛刺，支持双游标测量（$\Delta t$、$1/\Delta t$、$\Delta f$）与校准级 Radix-2 FFT。
- **工程级滤波器设计 & 一键导出代码**：支持窗函数法 FIR 与双线性变换 Butterworth SOS IIR，一键导出可直接编译运行的 **STM32 ARM CMSIS-DSP**（自动处理 `arm_biquad_cascade_df2T_f32` 反号规范）、**纯 C99**、**Python (`scipy.signal`)** 和 **MATLAB** 代码。
- **硬件串口直连**：基于 WebSerial 直连 STM32 / ESP32 / Arduino，原生兼容 VOFA+ FireWater（CSV）与 JustFloat（二进制 `float32`）协议。
- **Tech Stack**：`TypeScript` · `React` · `Canvas2D` · `Web Worker` · `WebSerial` · `CMSIS-DSP` · `Vitest`

---

### STM32 信号采集与频谱分析终端 *(In Progress)*
- 基于 STM32（Cortex-M4/M7）的片上信号采集与实时频谱分析下位机，与 **DSPForge** 组成完整“下位机采集 + 上位机分析与滤波器验证”闭环。
- 采用 `TIM` 触发 `ADC + DMA` 双缓冲实现连续无丢点采集，片上运行 CMSIS-DSP 实时加窗 FFT，并结合 MATLAB / Python 与 DSPForge 完成频谱与滤波精度交叉校验。
- **Tech Stack**：`C` · `STM32 HAL/LL` · `DMA` · `TIM` · `ADC` · `CMSIS-DSP` · `UART`

---

## Tech Stack

| 领域 | 技术与工具 |
| :--- | :--- |
| **编程语言** | C（主力）、TypeScript、Python、MATLAB、C++ |
| **嵌入式平台** | STM32（Cortex-M4 / M7，HAL / LL 库及底层寄存器配置）、FreeRTOS |
| **外设与通信协议** | ADC、DMA、TIM、UART、SPI、I2C、WebSerial（FireWater / JustFloat） |
| **数字信号处理** | FFT 频谱分析、FIR 窗函数法、Butterworth SOS IIR、ARM CMSIS-DSP、MATLAB 建模校验 |
| **工具链与仪器** | STM32CubeMX、STM32CubeIDE / Keil MDK / ARM-GCC、Git / GitHub Actions、示波器、逻辑分析仪 |

---

## Current Focus

- **STM32 片上信号链路优化**：DMA 双缓冲、内存对齐、Cache 一致性与实时滤波流水线
- **嵌入式调试工具链**：持续迭代 DSPForge（v0.2 计划：2D STFT 语谱瀑布图、Z 平面交互零极点、Rust/WASM DSP 内核）
- **工程化与自动化测试**：用可复现的单元测试与脚本验证替代人工盲调

---

<div align="center">

📍 Xi'an, China · Open to **2027 Summer Embedded Software Internships**

</div>
