# AN758x U-Boot

U-Boot for Airoha AN7581/AN7583 with a bilingual Web recovery interface.

面向 Airoha AN7581/AN7583 的 U-Boot，集成中英文 Web 恢复页面。

Hold Reset about one second after power-on to enter Web recovery.

上电约一秒后按住 Reset，即可进入 Web 恢复页面。

## Supported devices / 支持机型

| Target / 构建目标 | Device / 设备 | SoC | Storage / 存储 |
| --- | --- | --- | --- |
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

## Changes in this fork / 本 fork 的改动

Base: `naoki66/uboot-an758x` @ `a4bdf508`.  Every recovery fix that landed in
`pbs05/uboot-an758x` afterwards is included.

- **Whole-flash restore of backups ≥ 100 MB** — `HTTP_HDR_CONTENT_LEN_DIGIT_MAX_LEN`
  goes 10 → 16, so the POST parser finds the CRLF after a 9–10 digit
  `Content-Length` instead of silently closing the connection.
- **GigaDevice manufacturer identity** — `nand_esmt.c` points
  `chip->manufacturer.desc` at a `struct nand_manufacturer`, not at an ops table.
- **FiberHome AN4475-G2** — new board (dts, dtsi, env, defconfig) and SkyHigh
  S35ML04G3 (4 Gbit) in the TF-A SPI-NAND table.
- **Signed artifacts** — the workflow signs preloader/FIP with the Airoha SDK
  RSA-4096 key and verifies the certificate count before uploading.

Four recovery issues are addressed as well:

- **Large initramfs (#24)** — `CONFIG_SYS_BOOTM_LEN` is raised to 512 MiB and
  `bootm` clamps the decompression window to the DRAM actually free above the
  load address; if the ITB asks for a load address inside the FIT blob, the
  window moves above the blob instead of failing with
  `new format image overwritten`. The RAM boot panel sizes images from the
  upload window the device reports, and blocks nothing: selecting a bigger file
  explains why it may fail and asks for confirmation, then uploads and boots
  anyway.
  <br>内存启动面板按设备上报的可用窗口给出上限，超出时说明原因并请求确认，
  确认后仍可上传和运行。
- **RAM boot address from the live memory map** — uploads no longer target the
  compile-time `loadaddr` (0x90000000 on every board). `httpd` asks LMB for the
  free window below the U-Boot stack and claims the file at its bottom, which is
  `0x86e00000` on AN7581 — the first free byte after the `npu-binary`,
  `npu-pkt`, `npu-phyaddr` and `npu-rxdesc` no-map holes. Boards with 256 MiB
  work, 512 MiB boards are no longer pinned to the very top of their DRAM, and
  an address the DT reserves is refused instead of being overwritten. The claim
  also keeps `bootm` from parking the initrd on top of the image. `/api/device`
  reports `load_addr` and `load_free`; the panel shows the window and derives
  the ceiling from it (window − 40 MiB for the kernel, the rest split 1:7
  between the compressed initrd and the unpacked rootfs: 512 MiB → 45 MB,
  1 GiB → 109 MB, 2 GiB → 237 MB). `setenv ramboot_addr 0x…` forces an address
  and is validated against the same map.
  <br>内存启动不再使用编译期 `loadaddr`，改为取 U-Boot 栈以下 LMB 空闲窗口，
  从窗口底部（AN7581 上是 `0x86e00000`，即 NPU 保留段之后第一个空闲字节）开始
  放置；DT 里保留的地址会被拒绝而不是被覆盖。`/api/device` 新增 `load_addr`、
  `load_free`，页面按窗口计算上限（512 MiB → 45 MB，1 GiB → 109 MB，
  2 GiB → 237 MB）。`setenv ramboot_addr` 可强制指定地址，同样走这套校验。
- **No implicit UBI init (#33)** — `ubi part` counts eraseblocks holding data
  UBI did not write and refuses to attach when more than two are found, so a
  memory-resident U-Boot cannot erase the vendor layout just by booting.
  `setenv ubi_force 1` overrides once, and the check is cached per flash.
- **Bad blocks during whole-flash restore (#36)** — the restore panel asks for
  the image layout instead of guessing from the file size. *Whole-flash* needs
  a file exactly the size of the chip and keeps physical offsets (whatever
  sits at a bad block is dropped); *compact* skips bad blocks and lets the
  payload advance, matching an758x-stock2ubi output. Compact mode counts the
  good blocks first and refuses to start when the image cannot fit.
  Erase/write/verify failures mark the block bad and carry on instead of
  aborting halfway. The driver's bad-block list is shown before writing, so a
  backup taken from a different board is caught early.
- **Console commands that stall the page (#37)** — `dhcp`/`nfs`/`loadb` are
  refused with a hint to use the upload buttons; they take over the network
  loop and leave the page waiting forever. `tftpboot`/`tftp` are allowed:
  they reuse the recovery interface instead of replacing it, and the HTTP poll
  timeout now covers a whole transfer, so the page stays reachable and shows
  the progress as it arrives.
- **Flash writes keep the page alive** — `ubi_volume_write_stream()` feeds the
  image to UBI one logical eraseblock at a time and calls `service_network()`
  after every block; the readback check yields the same way every 2 MiB.
  Writing a large sysupgrade image therefore no longer blocks the HTTP loop,
  and the page never falls into "waiting for device". The per-LEB CRC pass that
  `ubi_check_volume()` would repeat is skipped, since the caller verifies the
  bytes it reads back. `MEMP_NUM_TCP_PCB` goes 8 → 16 so retries queued during a
  write still find a slot, and the page aborts a poll after 9 s, backs off, and
  reloads itself once when a flash job outlives the connection.
  <br>刷写系统改为按 LEB 分块写入，每块后处理网络；读回校验每 2 MiB 让出一次，
  大镜像不再堵住网页循环。连接池 8 → 16，页面轮询超时后退避，必要时自动重载一次。
