# 银牛 R132 深度相机相关资料

Inuitive **R132**（银牛 3D 视觉模组 / 芯明智能 基于 NU4000 的立体深度相机）的驱动、SDK、文档与例程合集，Windows / Linux / Android / ROS 一次取齐。

本仓库是厂商随货资料的镜像备档，**非官方仓库**。单个超过 100 MiB 的安装包不在 Git 历史里，见 [大体积安装包](#大体积安装包release-附件)。

## 相机概览

| 项目 | 参数 |
| --- | --- |
| 深度原理 | IR 主动立体（双 Mira130 单色传感器 + 红外投射器） |
| 深度范围 | 0.2 – 4.0 m |
| 深度视场角 | 88° × 58° |
| 深度分辨率 / 帧率 | 最高 1080 × 720 @ 30 FPS；848 × 480 与 544 × 360 支持 60 FPS |
| 深度误差 | < 2%（信噪比良好条件下） |
| 彩色相机 | GC2145，1600 × 1200，92° × 75° FOV，与深度对齐 |
| IMU | 6 轴，出厂已完成内外参标定 |
| 主处理器 | Inuitive NU4000 多核视觉 / AI SoC |
| 主机接口 | USB 3.0 Type-C、MIPI CSI-2 |
| 功耗 | 约 1.8 W（仅深度，15 FPS、3 ms 曝光） |
| 尺寸 / 温度 | 90 × 25 × 25 mm；工作温度 0 – 50 ℃ |
| 操作系统 | Windows、Linux、Android |

## 目录结构

```
银牛R132相机驱动及文档/          SDK 4.14.0003.46（2022 交付包）
├── 4.14.0003.46/
│   ├── WindowsX64/             Windows 驱动 + InuDev 工具
│   ├── Linux64_AMD64_gcc-7.4/  x86_64 deb 驱动
│   ├── Linux64_ARMv8_gcc-7.4/  arm64 deb 驱动
│   └── Android27_8.1_PRO/      Android 8.1 驱动、Apk、示例 App
├── R132产品简介-2022.pdf        产品规格
├── 模组安装及使用手册_V1.0.pdf   模组安装与使用
├── InuDev.pdf / InuDev.chm      SDK API 手册
├── Inuitive API.pdf             底层 API 说明
└── InuRos.pdf                   ROS 接口说明

SDK4.38/                        SDK 4.38.0001.16（2026 更新包）
├── windows SDK/                Windows 驱动、InuDev Pro / CNN、使用手册
├── windows上位机测试工具/        InuDemo Windows 评测工具
├── Linux/                      x86_64 deb + arm64 源码包
├── sdkinstall/                 Linux SDK 一键安装脚本
├── sample/example/example_4.38/ C++ / C# / Python / Android 参考例程
├── ROS1/ros1.zip               ROS1 驱动源码
└── ROS2/ros2.zip               ROS2 驱动源码
```

## 快速上手

### Windows

1. 双击 `SDK4.38/windows SDK/InuDriver_3.0.7.0-1.09_Setup_X64.exe` 装 USB 驱动。
2. 双击 `InuDev_Pro_4.38.0001.16_X64.exe` 装 SDK 与工具（全默认安装）。需要 AI / CNN 能力再装 `InuDev_CNN_4000_4.38.0001.16_X64.exe`，否则跳过。
3. 接上模组，用 `InuDemo` 上位机测试工具确认出图。

### Linux

x86_64：

```bash
sudo dpkg -i inudev_4.38.0001.16-1_amd64.deb
```

arm64（Jetson / RK 等）：解压 `InuSW_4.38.0001.16_fPro_linux_gcc-7.3_armv8.tar.gz`，用 `sdkinstall/` 里的脚本部署。两种方式具体参数见 `SDK4.38/Linux/Readme.txt`。

### C++ 例程

例程在 `SDK4.38/sample/example/example_4.38`，编译前先装好对应平台的 SDK，并改 `CPP/CMake/Build.cmake`：

- SDK 高于 4.24 要打开 `add_definitions(-D_BIG424_)`；
- 填好 `OpenCV_DIR`、`PCL_DIR` 的本地路径。

详细步骤见 `CPP/CppREADME.md`。

### ROS1 / ROS2

先装好 Linux SDK，再解压对应 zip：

```bash
unzip SDK4.38/ROS1/ros1.zip && cd ros1    # ROS2 用 ros2.zip
```

### Android

`银牛R132相机驱动及文档/4.14.0003.46/Android27_8.1_PRO/` 下含驱动、`InuView` 查看器 Apk 和示例 App 源码，目标为 Android 8.1（API 27）。

## 大体积安装包（Release 附件）

GitHub 单文件上限 100 MiB，下列文件无法进 Git，改放在 [Releases](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/tag/assets-4.38-and-4.14) 里，下载后放回对应目录即可使用：

| 文件 | 大小 | 原目录 |
| --- | --- | --- |
| [InuDev_CNN_4000_4.38.0001.16_X64.exe](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuDev_CNN_4000_4.38.0001.16_X64.exe) | 949 MiB | `SDK4.38/windows SDK/` |
| [InuDev_Pro_4.38.0001.16_X64.exe](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuDev_Pro_4.38.0001.16_X64.exe) | 157 MiB | `SDK4.38/windows SDK/` |
| [InuSW_4.38.0001.16_fPro_linux_gcc-7.3_armv8.tar.gz](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuSW_4.38.0001.16_fPro_linux_gcc-7.3_armv8.tar.gz) | 228 MiB | `SDK4.38/Linux/` |
| [inudev_4.38.0001.16-1_amd64.deb](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/inudev_4.38.0001.16-1_amd64.deb) | 171 MiB | `SDK4.38/Linux/` |
| [InuDemo20260209SDK438.zip](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuDemo20260209SDK438.zip) | 132 MiB | `SDK4.38/windows上位机测试工具/` |
| [InuDev_Pro_4.14.0003.46_X64.exe](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuDev_Pro_4.14.0003.46_X64.exe) | 159 MiB | `银牛R132相机驱动及文档/4.14.0003.46/WindowsX64/` |
| [inudev_4.14.0003.46-1_arm64.deb](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/inudev_4.14.0003.46-1_arm64.deb) | 256 MiB | `银牛R132相机驱动及文档/4.14.0003.46/Linux64_ARMv8_gcc-7.4/` |
| [inudev_4.14.0003.46-1_amd64.deb](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/inudev_4.14.0003.46-1_amd64.deb) | 163 MiB | `银牛R132相机驱动及文档/4.14.0003.46/Linux64_AMD64_gcc-7.4/` |
| [InuSampleApp_Full_4.14.0003.46.tar.gz](https://github.com/Astra-42/Inuitive-R132-depth-camera/releases/download/assets-4.38-and-4.14/InuSampleApp_Full_4.14.0003.46.tar.gz) | 197 MiB | `银牛R132相机驱动及文档/4.14.0003.46/Android27_8.1_PRO/` |

被上面替换掉的目录里都留了 `README.md`，写明该目录缺哪个文件、去哪里取。

## 版本说明

仓库里是两代 SDK，别混装：

- **4.14.0003.46**（2022）：随模组交付的完成版驱动与文档，只有二进制包，没有例程源码。
- **4.38.0001.16**（2026）：更新的一代，配 Windows / Linux 驱动、C++ 例程、ROS1/ROS2 源码与 InuDemo 上位机。

两代 Linux 包名相同（`inudev`），同一台机器只保留一个版本，装新版前先卸掉旧版。

## 来源与声明

资料由厂商（Inuitive / 芯明智能）随模组提供，版权归原厂所有，此处仅作备档与学习交流之用。如有版权问题请联系仓库所有者删除。