# c0环境配置

| 检查项 | 状态 | 实际值 |
|---|---|---|
| 操作系统 | ✅ | Ubuntu 20.04.6 LTS（课程发放虚拟机 oucglslouc-vm，内核 5.15.0-139） |
| 运行方式 | ✅ | 直接在 Ubuntu VM 中开发（非 WSL2，课程提供整机 VM） |
| Git | ✅ | git version 2.25.1 |
| GCC / Make | ✅ | gcc (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0 / GNU Make 4.2.1 |
| RISC-V GCC | ✅ | riscv64-linux-gnu-gcc (Ubuntu 9.4.0-1ubuntu1~20.04.2) 9.4.0 |
| RISC-V Binutils | ✅ | GNU objdump (GNU Binutils for Ubuntu) 2.34 |
| GDB Multiarch | ✅ | GNU gdb (Ubuntu 9.2-0ubuntu1~20.04.2) 9.2 |
| QEMU | ✅ | QEMU emulator version 8.2.0 |
| VS Code | ✅ | 已安装，打开 /home/ouc/os-labs/ouc-os-vm |
| 仓库 fork | ✅ | github.com/bao12442/ouc-os-vm |
| upstream | ✅ | https://github.com/erenphy/ouc-os-vm.git |
| make 编译 | ✅ | 通过，生成 kernel/kernel、kernel/kernel.asm、kernel/kernel.sym |
| make qemu 启动 | ✅ | 输出 xv6 kernel is booting / init: starting sh，出现 `$` 提示符 |

## 出现的问题及解决方案
Ubuntu 20.04 官方源 QEMU 为 4.2，不满足 Makefile 的 `MIN_QEMU_VERSION = 7.2`
   （否则 `make qemu` 报 `ERROR: Need qemu version >= 7.2`），故源码编译 QEMU 8.2.0
   并安装至 `/usr/local`（PATH 优先级高于 `/usr/bin`），现已无版本报错。
