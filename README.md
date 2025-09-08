[![Build_special_firmware](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner-direct.svg)](https://github.com/vshymanskyy/StandWithUkraine/blob/main/docs/README.md)


# Tasmota Espressif 32: [PlatformIO](http://platformio.org) 开发环境配置 
[![Examples](https://github.com/Jason2866/platform-espressif32/actions/workflows/examples.yml/badge.svg)](https://github.com/Jason2866/platform-espressif32/actions/workflows/examples.yml)  [![GitHub Releases](https://img.shields.io/github/downloads/tasmota/platform-espressif32/total?label=downloads)](https://github.com/tasmota/platform-espressif32/releases/latest)

乐鑫科技（Espressif Systems）是一家私有的无晶圆厂半导体公司，以提供高性价比的无线通信微控制器而闻名。他们的创新解决方案广泛应用于移动设备和物联网（IoT）应用中。

# 使用方法

1. [安装 PlatformIO](http://platformio.org)
2. 创建 PlatformIO 项目并添加配置 [platformio.ini](http://docs.platformio.org/page/projectconf.html)

## Tasmota release Arduino 3.1.4 and IDF 5.3.4
支持的芯片包括 ESP32/ESP32solo1、ESP32C2、ESP32C3、ESP32C6、ESP32S2、ESP32S3、P4 和 ESP32-H2 等
```
[platformio]
platform = https://github.com/tasmota/platform-espressif32/releases/download/2025.09.30/platform-espressif32.zip
framework = arduino
```
## 混合编译：构建自定义 Arduino IDF 库
在 `[env]` 中添加 `custom_sdkconfig` 选项，将使用框架的 sdkconfig 设置编译 Arduino 库，并应用 `custom_sdkconfig` 中的修改。编译完成后，Arduino 项目 `[env]` 会使用这些自定义库进行编译。

示例：仅为 `[env:esp32-no-PPP]` 关闭 PPP 调制解调器支持 
```
[env:esp32-no-PPP]
board = esp32dev
custom_sdkconfig = '# CONFIG_LWIP_PPP_SUPPORT is not set'
```
```
[env:esp32solo1]
board = esp32-solo1
```
已发布的框架可以在 [这里下载](https://github.com/tasmota/arduino-esp32/releases)

# 配置

请参考 [Platform IO 开发文档](http://docs.platformio.org/page/platforms/espressif32.html).
