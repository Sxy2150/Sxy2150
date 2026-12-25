<div align="center">

# Hi, I'm Sxy2150

**嵌入式软件开发 & 数字信号处理 · 西安电子科技大学（2028 届）**

[![DSPForge Live Demo](https://img.shields.io/badge/Live_Demo-DSPForge-22d3ee?style=flat-square&logo=githubpages&logoColor=white)](https://sxy2150.github.io/DSPForge/)
[![GitHub](https://img.shields.io/badge/GitHub-Sxy2150-181717?style=flat-square&logo=github)](https://github.com/Sxy2150)
[![Location](https://img.shields.io/badge/Location-Xi'an,_China-334155?style=flat-square)]()

</div>

---

西安电子科技大学 电子信息工程专业在读（2028 届），专注于**嵌入式软件开发**、**数字信号处理（DSP）片上实现**与**硬件调试上位机工具链**，计划申请 2027 年暑期嵌入式软件实习岗位。

## Featured Projects

### [DSPForge](https://github.com/Sxy2150/DSPForge) `v0.2.1` · [Live Demo ↗](https://sxy2150.github.io/DSPForge/)
> Browser-native 100 MHz Bench Signal Generator, Triggered Oscilloscope, Real-time FFT, Analog & SPICE Circuit Simulator, and Filter Code Generator.

<p align="center">
  <a href="https://sxy2150.github.io/DSPForge/">
    <img src="https://raw.githubusercontent.com/Sxy2150/DSPForge/main/docs/assets/demo.gif" alt="DSPForge Live Demo" width="88%" />
  </a>
</p>

- **100 MHz 台式自定义信号源 + 硬件级触发示波器**：支持多分量叠加（正弦/方波/三角/锯齿/脉冲/Sinc）、AM/FM/Chirp/Burst、安全自定义公式 $f(t)$；内置 **HF-Reject 零拷贝亚采样边沿触发**、防吉布斯智能 `Sin(x)/x` 与 DPO 包络渲染、二维横纵轴缩放平移、双游标（$\Delta t / \Delta f$）与校准级 Radix-2 FFT。
- **模拟电路 & 自定义 SPICE 网表仿真**：内置 RC / RLC / Sallen-Key 参数化建模与实时 SVG 原理图；支持导入 `.cir/.sp/.net` SPICE 网表并在浏览器用 **预分解 LU 梯形法 MNA** 实时跑瞬态波形与复数频响。
- **工程级滤波器设计与代码导出**：FIR / Butterworth SOS IIR 一键导出 **STM32 ARM CMSIS-DSP**（自动处理 `arm_biquad_cascade_df2T_f32` 反号规范）、**纯 C99**、**Python** 和 **MATLAB** 代码，并支持 WebSerial 直连 STM32（FireWater / JustFloat）。
- **Tech Stack**：`TypeScript` · `React` · `Canvas2D` · `Web Worker` · `WebSerial` · `MNA / SPICE` · `CMSIS-DSP` · `Vitest (47 tests)`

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
