[![BBK Linux · 像素山谷里的学习机与企鹅](https://raw.githubusercontent.com/BBK-Linux/bbk-linux.github.io/main/assets/valley.webp)](https://bbk-linux.github.io/)

# BBK Linux

让步步高学习机跑上 Linux。我们从 **步步高 9588 的君正 JZ4730 版本**开始，尝试从原系统加载内核，在内存中启动 Linux，观察第一个用户程序能否运行。

**[访问官网](https://bbk-linux.github.io/)**　·　[移植计划](https://bbk-linux.github.io/#devices)　·　[提交真机记录](https://github.com/BBK-Linux/bbk-linux.github.io/issues/new?template=device.yml)　·　[支持项目](https://bbk-linux.github.io/#support)

### 手边有一台 9588？

同一型号有 JZ4720、JZ4730 和 JZ4740 三种主控。先[识别设备和芯片](https://github.com/HelloClyde/BBK9588-bda-sdk/blob/main/docs/verified/hardware_detection_api.md)，再对照相应的测试说明。反馈时请注明机型、主控、系统版本和最后一屏的内容。

### 相关开发工具

| 项目 | 用途 |
| --- | --- |
| [BDA SDK](https://github.com/HelloClyde/BBK9588-bda-sdk) | 用 C 编写、编译和打包原生应用 |
| [9588 Emulator](https://github.com/HelloClyde/bbk9588-emulator) | 用 QEMU 观察 JZ4740 版原系统的运行情况 |
| [BDA Loader](https://github.com/HelloClyde/9588-bda-loader) | 在学习机上选择和启动 BDA 程序 |

---

**[BBK Linux in English](https://bbk-linux.github.io/?lang=en)** · An independent community effort to bring Linux to BBK learning handhelds, starting with the JZ4730 variant of the 9588. Unaffiliated with BBK.
