# lyuyee-uboot for AN758x

U-Boot for Airoha AN7581/AN7583 with a bilingual web recovery interface.

面向 Airoha AN7581/AN7583 的 U-Boot，集成中英文 Web 恢复页面。

Hold Reset about one second after power-on to enter Web recovery.

上电约一秒后按住 Reset，即可进入 Web 恢复页面。

## Upstream / 上游关系

This repository is the third generation of the same project / 本仓库是同一项目的第三代分支：

| Repository | Role / 角色 |
| --- | --- |
| [pbs05/uboot-an758x](https://github.com/pbs05/uboot-an758x) | Original project / 原始项目 |
| [naoki66/uboot-an758x](https://github.com/naoki66/uboot-an758x) | Fork of `pbs05` / 基于 `pbs05` 的分支 |
| [lyuyee/uboot-an758x](https://github.com/lyuyee/uboot-an758x) | This repository / 本仓库 |

This fork starts from `naoki66/uboot-an758x` @ `a4bdf508`, and also carries the
recovery fixes that landed in `pbs05/uboot-an758x` afterwards.<br>
本仓库基于 `naoki66/uboot-an758x`（`a4bdf508`），并同步了此后进入
`pbs05/uboot-an758x` 的恢复相关修复。

## Supported devices / 支持机型

| Target / 构建目标 | Device / 设备 | SoC | Storage / 存储 |
| --- | --- | --- | --- |
| `an4475-g2` | FiberHome AN4475-G2 | AN7581 | SPI NAND |
| `hg5382a` | FiberHome HG5382A | AN7581 | Parallel NAND |
| `hg5585f-ct` | FiberHome HG5585F CT | AN7581 | Parallel NAND |
| `hg5585f-cu` | FiberHome HG5585F CU | AN7581 | Parallel NAND |
| `hm2004-du` | H3C HM2004-DU | AN7581 | SPI NAND |
| `xg2010g` | Gemtek XG2010G | AN7581 | SPI NAND |
| `xg2010g-2g` | Gemtek XG2010G (2 GiB) | AN7581 | SPI NAND |
| `xr1710g` | Gemtek XR1710G | AN7581 | SPI NAND |
| `zn504xg-d` | ZNXT ZN504XG-D | AN7581 | SPI NAND |
| `zn515xg-d` | ZNXT ZN515XG-D | AN7581 | SPI NAND |
| `ung00a` | UnionMan UNG00A | AN7581 | SPI NAND |
| `xg-040g-md` | Nokia XG-040G-MD | AN7581 | SPI NAND |
| `xg-040g-md-1g` | Nokia XG-040G-MD (1 GiB) | AN7581 | SPI NAND |
| `xg-040g-tf` | Nokia XG-040G-TF | AN7581 | SPI NAND |
| `xg-040g-tf-1g` | Nokia XG-040G-TF (1 GiB) | AN7581 | SPI NAND |
| `xg-040g-mf` | Nokia XG-040G-MF | AN7583 | SPI NAND |
| `xg-040g-mf-1g` | Nokia XG-040G-MF (1 GiB) | AN7583 | SPI NAND |

## Build / 构建

```sh
export CROSS_COMPILE=/path/to/aarch64-linux-musl-
export ARM32_CROSS_COMPILE=/path/to/arm-none-eabi-
export MBEDTLS_DIR=/path/to/mbedtls-3.4.1
export BUILD_JOBS=$(nproc)

./scripts/build-an758x.sh hg5585f-ct
```
Artifacts are written to `output/<target>/` / 产物位于 `output/<target>/`

The tag shown on the web page comes from `VERSION` (override with
`WEB_VERSION=...`); `git describe --tags` is the fallback.<br>
网页显示的版本号来自 `VERSION` 文件（可用 `WEB_VERSION` 环境变量覆盖），
缺省时回落到 `git describe --tags`。

## Installation / 刷入

### Automatic / 自动刷机

Run [AN758x-Stock2UBI](https://github.com/pbs05/an758x-stock2ubi) from the
stock system. Back up the needed partitions, then upload `*-preloader.bin` or
`*-firstblock.bin` together with
`*-bl31-u-boot.fip`. The tool writes the recovery bootloader and reboots.<br>
在原厂系统中运行 [AN758x-Stock2UBI](https://github.com/pbs05/an758x-stock2ubi)，
备份需要保留的分区，然后上传 `*-preloader.bin` 或 `*-firstblock.bin`，以及
`*-bl31-u-boot.fip`。工具写入恢复引导后自动重启。

### Manual / 手动刷机

1. Back up every MTD partition and UBI volume.<br>
   备份全部 MTD 分区和 UBI 卷。
2. Write one BL2 image at the beginning of NAND:<br>
   在 NAND 开头写入以下一种 BL2 镜像：

   - Write `*-firstblock.bin` from NAND offset `0x0`.<br>
     从 NAND `0x0` 偏移写入 `*-firstblock.bin`。
   - Leave the first `0x800` bytes erased and write `*-preloader.bin` from
     NAND offset `0x800`.<br>
     保持前 `0x800` 字节为擦除态，从 NAND `0x800` 偏移写入
     `*-preloader.bin`。
3. Boot the device. When BL2 requests a FIP, press `x` and send
   `*-bl31-u-boot.fip` through XMODEM.<br>
   启动设备；BL2 请求 FIP 时按 `x`，通过 XMODEM 发送
   `*-bl31-u-boot.fip`，临时进入 U-Boot。

With either method, connect Ethernet and open `http://192.168.0.1/` (the first
boot may take about one minute). For the first installation, select
**Rebuild UBI / 重建 UBI**, then write `*-bl31-u-boot.fip`, restore the board-data
volumes, upload the sysupgrade image, and select **Boot system / 启动系统**.<br>
通过以上任一方法进入 U-Boot 后，连接网线并打开 `http://192.168.0.1/`（首次启动
可能需要约一分钟）。首次安装选择 **重建 UBI**，随后写入 `*-bl31-u-boot.fip`、
恢复板级数据卷、上传 sysupgrade 镜像，最后选择 **启动系统**。

Subsequent upgrades use **Install system / 刷写系统** directly.

后续升级直接使用 **刷写系统**。

## TF-A sources / TF-A 来源

- [Ansuel/atf-airoha](https://github.com/Ansuel/atf-airoha)
- [mkshevetskiy/atf-airoha](https://github.com/mkshevetskiy/atf-airoha)
- [Yuzhii0718/atf-airoha](https://github.com/Yuzhii0718/atf-airoha)

## Changes in this fork / 本仓库的改动

Compared with the direct upstream `naoki66/uboot-an758x` / 相对直接上游
`naoki66/uboot-an758x` 的改动：

- **Large images over RAM boot (#24)** — `CONFIG_SYS_BOOTM_LEN` is raised to
  512 MiB and `bootm` sizes its decompression window from the memory actually
  free. The RAM boot panel shows the ceiling for the board and lets an oversized
  image through after one confirmation instead of blocking it.
  <br>内存启动大镜像：`CONFIG_SYS_BOOTM_LEN` 提到 512 MiB，`bootm` 按实际空闲
  内存决定解压窗口；页面对超限镜像给出上限与失败原因，确认后仍可上传运行。
- **RAM boot address from the live memory map** — uploads no longer use the
  compile-time `loadaddr`; the free LMB window below the U-Boot stack is claimed
  from its bottom, so DT reserved regions are avoided and `bootm` cannot park
  the initrd on top of the image.
  <br>内存启动地址：不再使用编译期 `loadaddr`，改为占用 U-Boot 栈以下 LMB
  窗口的底部，自动避开 DT 保留段，`bootm` 也不会把 initrd 放到镜像上。
- **Bad blocks during whole-flash restore (#36)** — the restore panel asks for
  the image layout (whole-flash or compact) instead of guessing from the file
  size, shows the driver's bad-block list before writing, and marks a block bad
  and continues when erase/write/verify fails.
  <br>整片 Flash 恢复：写入前显式选择「整片（保留坏块位置）」或「紧凑（跳过
  坏块）」，可先查看坏块清单，单块失败只标记坏块并继续。
- **Flashing no longer stalls the page** — UBI is written one logical eraseblock
  at a time with the network serviced after each block, the readback check yields
  every 2 MiB, and `MEMP_NUM_TCP_PCB` goes 8 → 16 so queued retries still find a
  slot. The page aborts a slow poll, backs off, and reloads itself once.
  <br>刷写不卡网页：UBI 按 LEB 分块写入、每块后处理网络，读回校验分段让出，
  连接池 8 → 16；页面轮询超时后退避，必要时自动重载一次。
- **Console commands that blocked the page (#37)** — `dhcp`/`nfs`/`loadb` are
  refused with a pointer to the upload buttons, while `tftpboot`/`tftp` reuse the
  recovery netif and the HTTP poll timeout now covers a whole transfer.
  <br>控制台命令：`dhcp`/`nfs`/`loadb` 提示改用上传按钮；`tftpboot`/`tftp`
  复用网页网卡，HTTP 轮询超时覆盖整个传输，页面不会失去响应。
- **No false UBI re-init (#33)** — eraseblocks already marked bad no longer count
  as data UBI did not write, so a memory-resident U-Boot does not refuse to
  attach to its own UBI. `setenv ubi_force 1` still overrides once.
  <br>UBI 扫描：已标记的坏块不再计入「外来块」，内存运行的 U-Boot 不会误判
  并拒绝挂载；`setenv ubi_force 1` 仍可强制一次。
- **Strict signature checks in CI** — the build signs preloader and FIP as
  before, but CI now verifies every signature TOC and fails the run instead of
  silently shipping an unsigned or miscounted image.
  <br>签名校验：产物仍按上游流程签名，CI 改为逐个校验签名 TOC，缺签名或证书
  数量不符直接让构建失败，不再静默放过。
- **Whole-flash restore of images ≥ 100 MB** — the POST header parser accepts up
  to 16 `Content-Length` digits, so a 9–10 digit length no longer makes the
  server close the connection without an answer.
  <br>整片恢复大镜像：POST 头部解析放宽到 16 位 `Content-Length`，9–10 位的
  长度不会再让服务端静默断开连接。
- **GigaDevice NAND identity** — `nand_esmt.c` points the manufacturer
  descriptor at a `struct nand_manufacturer` instead of an ops table, so
  GigaDevice chips are identified correctly.
  <br>GigaDevice NAND：修正 `nand_esmt.c` 中的厂商描述符指向，GigaDevice 颗粒
  可被正确识别。
- **Web interface** — the version comes from the `VERSION` file, the header links
  the three repositories, and the RAM boot and restore hints spell out which file
  each option expects.
  <br>网页：版本号由 `VERSION` 文件注入，页头链接三代仓库，内存启动与整片
  恢复的说明写清各自适用的文件。
- **FiberHome AN4475-G2** — restored from `pbs05/uboot-an758x`; the target that
  `naoki66/uboot-an758x` no longer builds is back in the default list.
  <br>机型：恢复 `naoki66/uboot-an758x` 未再包含的 FiberHome AN4475-G2，
  与其它机型一起构建。

## Credits / 致谢

- **pbs05** — author of [pbs05/uboot-an758x](https://github.com/pbs05/uboot-an758x),
  the original AN758x U-Boot with its web recovery interface, the board set, the
  signed build pipeline, and the `an758x-stock2ubi` flashing tool this project
  installs with.
- **naoki66** — author of [naoki66/uboot-an758x](https://github.com/naoki66/uboot-an758x),
  which this fork is based on: the multi-capacity board variants and many
  recovery fixes originate there.

  Thank you both. Without your work this repository would not exist.<br>

- 感谢 **pbs05** 创建并维护 [pbs05/uboot-an758x](https://github.com/pbs05/uboot-an758x)
  ——原始项目、Web 恢复界面、机型支持、签名构建流程，以及本项目刷机所用的
  `an758x-stock2ubi` 工具均出自这里；感谢 **naoki66** 维护
  [naoki66/uboot-an758x](https://github.com/naoki66/uboot-an758x)——本仓库的
  多容量机型与大量恢复修复都源于该项目。没有他们的工作，就不会有这个分支。
