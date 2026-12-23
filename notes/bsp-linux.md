# BSP、Linux 内核与驱动开发、芯片原厂底层软件开发

## 1.Linux系统编程

[野火《Linux基础与应用开发实战指南》](https://doc.embedfire.com/linux/rk356x/linux_base/zh/latest)

## 2.嵌入式 Linux 系统移植

[野火《嵌入式 Linux 镜像构建与部署》](https://doc.embedfire.com/linux/rk356x/build_and_deploy/zh/latest)

## 3.Linux 基础驱动开发

[野火《嵌入式 Linux 驱动开发实战指南》](https://doc.embedfire.com/linux/rk356x/driver/zh/latest)

## 4.Linux 内核核心机制

以源码/资料阅读为主

| 学习内容 |
| --- |
| 进程调度、上下文切换、CFS、EEVDF |
| MMU、页表、伙伴系统、SLUB、虚拟内存 |
| 原子操作、Mutex、Spinlock、RCU |
| DMA、Cache 一致性、IOMMU、设备模型 |

## 5.工业级 BSP 开发

在野火的 **build_and_deploy** 和 **driver** 已经学习了根文件系统构建(厂商 SDK 系统构建)、内核电源管理(电源管理、**Runtime PM**)。

可继续学习 **Yocto** 专项资源。

## 6.独立工程项目

基于 **ARM64 SoC** 的工业物联网网关 **BSP** 定制与驱动开发项目。

![整体软件与硬件框架](../images/architecture.svg)

项目应包含：

- U-Boot 定制与启动流程分析。
- Linux 内核裁剪、编译和移植。
- 板级设备树编写。
- 至少两种自主编写的外设驱动。
- 基于 Buildroot 或 Yocto 的系统镜像。
- C 语言数据采集服务。
- 启动耗时、内存占用、中断延迟等性能测试。
- 驱动加载失败、设备树错误等故障排查记录。
- 完善的 Git 仓库、README 和可复现构建流程。