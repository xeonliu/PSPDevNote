# Physical Memory Space 物理地址空间

PSP 的物理地址空间大小为 512 MiB，覆盖 0x00000000 – 0x1FFFFFFF.

| 物理起始地址 | 物理结束地址 | 容量 | SC 视角 | ME 视角 |
|---|---|---:|---|---|
| `0x00000000` | `0x001FFFFF` | 2 MiB | - | ME eDRAM |
| `0x00010000` | `0x00013FFF` | 16 KiB | Scratchpad | ME eDRAM 内部 |
| `0x00200000` | `0x003FFFFF` | 2 MiB | — | 扩展 eDRAM |
| `0x04000000` | `0x041FFFFF` | 2 MiB | GE VRAM | VME、DMA 等局部硬件 |
| `0x04200000` | `0x043FFFFF` | 2 MiB | GE 4 MiB 模式扩展区 | TODO |
| `0x08000000` | `0x087FFFFF` | 8 MiB | DDR 内核区域 | 共享 DDR |
| `0x08800000` | `0x09FFFFFF` | 24 MiB | DDR 用户区域 | 共享 DDR |
| `0x0A000000` | `0x0BFFFFFF` | 32 MiB | 扩展 DDR 用户区域 | 共享 DDR |
| `0x1C000000` | — | — | MMIO 硬件寄存器 | MMIO 硬件寄存器 |
| `0x1FC00000` | — | — | Reset Vector | Reset Vector |

# Virtual Memory Space 虚拟地址空间

不管怎样，代码或者程序能够访问的地址都是虚拟地址，这些虚拟地址能够访问哪些内容尤其重要。

在 PSP 上，虚拟地址空间和物理地址空间的映射是直接映射，由最高位决定类型，低29位为物理地址。

| 虚拟地址范围 | MIPS 地址段 | PSP 常用名称 | 是否经过 CPU 缓存 | 访问权限 | CPU |
|---|---|---|---|---|---|
| `0x00000000–0x3FFFFFFF` | KUSEG | KU0 | Cached | User / Kernel |SC（TODO）|
| `0x40000000–0x7FFFFFFF` | KUSEG | KU1 | Uncached | User / Kernel |SC/ME|
| `0x80000000–0x9FFFFFFF` | KSEG0 | K0 | Cached | Kernel |SC/ME|
| `0xA0000000–0xBFFFFFFF` | KSEG1 | K1 | Uncached | Kernel |SC/ME|

> 文档：MIPS32 Architecture Volume III — Privileged Resource Architecture，Revision 3.12，第 28 页
> The kseg0 and kseg1 Unmapped Segments provide a window into the least significant 2²⁹ bytes of physical memory.

例如可以将用户态 Cached 地址转换为 Uncached
```
ptr = (void *)((uintptr_t)ptr | 0x40000000);
```

# 地址转换方法

```
// Physical → Virtual
KU0 = PA | 0x00000000;
KU1 = PA | 0x40000000;
K0  = PA | 0x80000000;
K1  = PA | 0xA0000000;

// KSEG0 / KSEG1 → Physical
PA = VA & 0x1FFFFFFF;
```

| 转换 | 操作 |
|---|---|
| KU0 → KU1 | `addr \| 0x40000000` |
| KU1 → KU0 | `addr & ~0x40000000` |
| K0 → K1 | `addr \| 0x20000000` |
| K1 → K0 | `addr & ~0x20000000` |
| K0/K1 → PA | `addr & 0x1FFFFFFF` |
| PA → K0 | `addr \| 0x80000000` |
| PA → K1 | `addr \| 0xA0000000` |

