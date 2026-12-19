## 6ULL的IO是复用的
**主要函数物理引脚有限**，通过一系列寄存器告诉芯片这个管管脚的作用

通过配置复用寄存器实现相应的复用功能

IOMUXC_SW_**MUX**_CTL_PAD_XX_XX 和 IOMUXC_SW_**PA**D_CTL_PAD_XX_XX 这两
种寄存器都是配置 IO 的，注意是 IO！不是 GPIO，GPIO 是一个 IO 众多复用功能中的一种

PAD是用来配置IO速度等，也就是说是属性配置

你提到的“8个寄存器”，指的是 GPIO **模块自身的寄存器**，
它们独立于之前讨论的 IOMUXC（引脚复用和电气属性）配置。
在 i.MX6ULL 的每组 GPIO（GPIO1~GPIO5）中，都有一套这样的寄存器，偏移地址从 0x00 到 0x1C，共 8 个


这些寄存器在物理上属于不同外设模块的寄存器，不是同一块 RAM/Flash

## 6ULL有5组GPIO控制器，每个GPIO控制器设置上可以管理32个GPIO，但实际上不会满

i.MX6ULL有5个GPIO控制器，每个控制器内部有8个GPIO寄存器。
CPU通过访问不同控制器的寄存器，来控制对应的GPIO引脚。
<img width="735" height="753" alt="image" src="https://github.com/user-attachments/assets/bd470e54-1ef7-4dd9-9528-5df6d7c14e07" />


# 虚拟机找不到USB设备

- 显示名称：VMware USB Arbitration Service
- 服务名称：VMUSBArbService
USB仲裁服务没有打开


