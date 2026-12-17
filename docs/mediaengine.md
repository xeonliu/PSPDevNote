# Media Engine (ME): PSP's second CPU

PSP拥有两颗CPU。

## 6.61 固件如何选择 ME 镜像

Tachyon 是 PSP 的主芯片，内部包括 Allegrex CPU、Media Engine 和 AVC 解码单元。固件 6.61 的 `me_wrapper` 读取的是 **Tachyon 的硬件版本号**，不是 Allegrex 的版本号。按已知零售机型对照，`0x00500000` 这条分界线正好把 PSP-1000 和 PSP-2000 及后续机型分开。

### 反汇编中的版本判断

`me_wrapper` 在 `0x23ec` 处的导入桩对应 `sceSysreg_driver` 的 NID `0xE2A5D1EE`，即 `sceSysregGetTachyonVersion`。

```asm
1dac: jal   sceSysregGetTachyonVersion
1db0: lui   $s0, 0x4f           ; jal 的延迟槽
1db4: ori   $s1, $s0, 0xffff    ; $s1 = 0x004FFFFF
1db8: slt   $v1, $s1, $v0       ; $v1 = (0x004FFFFF < version)
```

返回值在 `$v0` 中。`slt` 做有符号比较，对下表中的版本号，结果为 1 就表示版本至少为 `0x00500000`。`0x1e04` 和 `0x20b8` 也有相同的比较。这几处代码只区分两组芯片，没有直接判断机型。

### 两组镜像如何处理 CAVLC

- **PSP-1000**（版本 ≤ `0x004FFFFF`）使用 `meimg`、`me_sdimg`、`me_blimg` 等镜像。其中 `me_blimg` 处理 H.264 Baseline 视频时，用软件解码 CAVLC，再经 `0x0380` / `0x0381` FIFO 把解出的系数送给硬件。
- **PSP-2000 及后续机型**（版本 ≥ `0x00500000`）使用 `me_t2img`，直接调用 Bank 3 的硬件 CAVLC 解码器。

**为什么分两条路径？** 一种推测是新版 Tachyon 改动了 AVC 单元。早期芯片的硬件 CAVLC 功能可能不完整或存在缺陷，软件解码后再送入 FIFO 可以绕过这一步。仅凭驱动实现无法确定 Sony 的设计动机，也无法确认镜像名中的 `t2` 是否指 Tachyon 2。

**Slim 上还有这个 FIFO 吗？** 已分析的新版镜像没有访问这对端口。驱动不使用某个接口，不能证明芯片已移除它。要确认 PSP-2000 上的 FIFO 是否仍可用，还需在实机上验证。

### Tachyon 版本与主板对照

下表选自 [PSPident 社区整理的主板资料](https://www.pspx.ru/forum/showthread.php?page=21&t=81203)，仅列部分主板。同一版本可能对应多款主板，甚至跨机型，例如 `0x00600000` 同时出现在 PSP-2000 和 PSP-3000 上。

| Tachyon 版本 | 主板示例 | 机型 |
| --- | --- | --- |
| `0x00140000` | TA-079 v1 | PSP-1000 |
| `0x00200000` | TA-079 v2、v3 | PSP-1000 |
| `0x00300000` | TA-081 | PSP-1000 |
| `0x00400000` | TA-082、TA-086 | PSP-1000 |
| `0x00500000` | TA-085、TA-088 v1/v2 | PSP-2000 |
| `0x00600000` | TA-088 v3、TA-090 v2 | PSP-2000、PSP-3000 |
| `0x00720000` | TA-091 | PSP Go |
| `0x00800000` | TA-094 | PSP Go |
| `0x00810000` | TA-093、TA-095 | PSP-3000 |
| `0x00820000` | TA-095 v2 | PSP-3000 |
| `0x00900000` | TA-096、TA-097 | PSP Street |

## 使用 ME 的项目与早期开发笔记

列举一下使用ME的项目
+ yabause(2011)
```
0.9.12 -> 0.9.13
 general:
  - Removed Carbon, PSP, Wii and Windows ports
0.9.10 -> 0.9.11
 psp port:
  - Added support for Media Engine CPU
  - Improvements to the PSP port 
```
+ DaedalusX64 / daedalus
+ IridescentRose / MElib

看来看去，越看越累。不写代码在这里瞎研究就是这个坏处。
还有个古早版本的MELib，不知道有没有用。
或许新旧PSPSDK的衔接就在这里：使用PRX文件！

这个东西目前搞不太懂，操作ME需要修改各种奇怪的硬件寄存器（在较高的虚拟地址上），注释过少资料过少，有赖进一步探索，一时半会儿搞不清楚，先观望一下看看能否有老外封装出可用的库。

melib.h
```C
/*
PMP Mod
Copyright (C) 2006 jonny

/*
simple lib to use the psp me

a lot of code is taken from here: http://forums.ps2dev.org/viewtopic.php?t=2652
thanks to crazyc, mrbrown, Brunni, xdeadbeef and anyone else involved
(major optimizations in libavcodec are done with the me)
*/
```