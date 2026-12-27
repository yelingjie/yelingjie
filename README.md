# 你好，我是 yelingjie 👋

> 嵌入式开发 · RTOS · STM32 / ESP32 · 调试工具

这里记录我在嵌入式开发中的一些开源实践，主要围绕 MCU、RTOS 和调试工具。

## 开源项目

### [esp32-wifi-dap](https://github.com/yelingjie/esp32-wifi-dap)

**ESP32 Wi-Fi 无线调试探针**：用 ESP32 做 CMSIS-DAP 探针，通过 Wi-Fi 将 STM32 的 SWD 调试能力延伸到电脑浏览器，省去额外的 USB 调试器和串口线。在网页中即可烧录固件、读取内存、查看 RTT 日志和变量波形，并提供本地 MCP 接入。

`Wi-Fi` `ESP32` `STM32` `CMSIS-DAP` `SWD` `C`

### [DDS_project](https://github.com/yelingjie/DDS_project)

**FreeRTOS 子主题发布/订阅框架**：参考 ROS 的 topic 模型，用消息队列、事件和互斥锁实现任务间异步通信。核心模块通过独立的 port 接口适配 RTOS，默认支持 FreeRTOS / ESP-IDF。

`FreeRTOS` `ESP-IDF` `Pub/Sub` `C`

### [msg_framework](https://github.com/yelingjie/msg_framework)

**轻量级 RTOS 消息通信框架**：基于消息队列实现模块间异步通信，支持 RT-Thread、FreeRTOS 和 Zephyr。核心代码约 300 行，采用 MIT 许可协议。

`RT-Thread` `FreeRTOS` `Zephyr` `Message Queue` `C`

### [my_clib](https://github.com/yelingjie/my_clib)

**嵌入式 C99 通用工具库**：提供浮点位转换、字节序、CRC / 校验和、BCD、HEX、缓冲区、数学与时间共 8 个模块、55 个函数。不依赖 RTOS、芯片 HAL、动态分配或 libm，可按需取用。

`C99` `Embedded` `Utilities`

---

如果这些项目对你有帮助，欢迎 Star ⭐ 或提 Issue 交流。
