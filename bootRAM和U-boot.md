## 为什么有了 Boot ROM 还需要 U-Boot？

Boot ROM 主要负责芯片上电后的初始引导-----通常由芯片厂商编写
上电后最先执行的芯片内部固化程序


u-boot是进一步复杂的引导----社区厂商编写
进一步引导 Linux 系统


              上电复位
                 ↓
         Boot ROM开始运行
                 ↓
      BOOT_MODE决定启动模式
                 ↓
      BOOT_CFG决定启动设备
                 ↓
         读取SD卡/eMMC
                 ↓
           IVT指明位置
                 ↓
        Boot Data提供大小
                 ↓
           DCD初始化DDR
                 ↓
         将程序搬运到DDR
                 ↓
        跳转到IVT.entry
                 ↓
          执行_start汇编
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
    裸机main()          U-Boot
                          ↓
                        Linux

## 处理器的工作模式

处理器的工作模式决定了 CPU 当前拥有的**权限**、能够访问的寄存器以及部分异常处理行为

- 普通应用程序运行在用户模式。
- 操作系统内核运行在特权模式。
- 发生普通中断时，处理器进入 IRQ 模式。
- 发生快速中断时，处理器进入 FIQ 模式。
- 发生特定异常时，处理器进入对应的异常模式。

SVC		裸机启动、系统初始化
IRQ		按键中断、定时器中断
USR		Linux 用户应用程序
SYS		特权程序、部分系统任务

**处理器复位后进入SVC模式**

            芯片上电复位
                  │
                  ▼
          CPU进入SVC模式
                  │
                  ▼
           执行Boot ROM
                  │
                  ▼
             初始化硬件
                  │
                  ▼
            加载裸机程序
                  │
                  ▼
             执行_start
                  │
                  ▼
          明确设置为SVC模式
                  │
                  ▼
             设置SP指针
                  │
                  ▼
              进入main

****ARM 处理器的部分工作模式拥有各自独立的寄存器。****

SVC模式    SP_svc
IRQ模式    SP_irq
FIQ模式    SP_fiq
ABT模式    SP_abt
UND模式    SP_und
在不同模式下**访问 sp**，实际上可能访问的是**不同的物理寄存器**



## CPU 怎么知道自己处于什么模式？

CPSR 寄存器 **当前程序状态寄存器**

<img width="432" height="141" alt="image" src="https://github.com/user-attachments/assets/48101c87-b905-4da6-a920-57fd2a66298d" />

**bic r0, r0, #0x1f**
r0 = r0 & (~0x1F);
按位清除

**orr r0, r0, #0x13**
按位或

## 不同工作模式拥有不同的 SP

<img width="789" height="363" alt="image" src="https://github.com/user-attachments/assets/650d5633-4169-42a1-809a-1af22a7cf32e" />
<img width="765" height="474" alt="image" src="https://github.com/user-attachments/assets/7f538dd2-be0b-4a80-bda7-7e3b358a4217" />

