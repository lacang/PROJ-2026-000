# 给 SD/TF 卡做可启动系统卡（M5 Cardputer Zero 类）

## 两阶段，顺序不能反

1. Phase 1：把官方系统镜像整卡 raw 烧录（清空整卡）。
2. Phase 2：把 kit/配置拷进烧完出现的 bootfs 分区（zero01-kit/）。

跳过 Phase 1 的症状：卡挂载正常、kit 文件全部校验通过、安全弹出都正常，但设备开不了机。原因是卡上没有系统，只是个带工具的 U 盘。遇到「写卡成功但不开机」，第一反应查是不是漏了整卡烧录，别往供电/屏幕/卡接触不良上猜。

## 找镜像

- 设备专用镜像在厂商 OSS：https://cardputer-zero-repo.oss-cn-shenzhen.aliyuncs.com/cardputerzero-trixie-arm64-latest.img.xz （压缩约 1.4 GB / 解压约 6.1 GB）。别拿通用树莓派镜像顶替：arm64 deb kit 钉死了 trixie + rpt 内核。
- 传之前容器侧跑 xz -t 验完整性，xz -l 看解压后字节数，记下 sha256。

## 镜像分区结构（没有 fdisk 时用 Python 读 MBR）

MBR 签名 0xaa55 在偏移 510；分区表从 446 起，每项 16 字节，类型在 +4，起始 LBA 在 +8（小端 uint32），扇区数在 +12。取镜像头 2MB 用 Python struct 解出各分区 type/LBA/扇区数即可判读，不必装 fdisk。

实测：type 0x0c = FAT32 bootfs（512 MB，起始 LBA 16384），type 0x83 = ext4 rootfs。烧完 Mac 自动挂 bootfs，kit 就放这里，路径是 /boot/firmware/zero01-kit/。

## 把镜像弄到 Mac（反向隧道慢）

- 未压缩 img（约 6 GB）走 ssh 管道只有约 3 MB/s（30 分钟），别这么传。
- 让 Mac 直接从 OSS 下压缩的 .xz（约 4.5 MB/s，5 分钟），本地解压，全程在 Mac 上做，不占隧道带宽。
- Mac 没有 xz 命令；bsdtar -xf 对裸 .xz 报 Unrecognized archive format（bsdtar 只认 tar.xz，不认裸 .xz）。用 Python 标准库 lzma 流式解压，不占内存，写法：ssh mac 后跑 python3 -c 导入 lzma、shutil，lzma.open 源文件、open 目标文件、shutil.copyfileobj 设 1MB 缓冲块。
- python3 的 lzma 是标准库、可用。写裸 lzma_OK 变量触发的 NameError 只是 shell 引号被吃掉的笔误，不是模块缺失，别误判成环境没装。
- dd 前核对 Mac 上最终字节数等于 xz -l 的解压后大小，一致才继续。

## 烧录（sudo，交还用户）

- raw 设备写入必须 root。工具安全层拒绝把密码管道给 sudo -S，不要绕过；给用户一条命令让他在 Mac 终端自己输（或做成双击 .command 文件）。
- 命令形态：diskutil unmountDisk diskN，然后 sudo dd if=镜像 of=/dev/rdiskN bs=4m，再 sync，最后 diskutil eject diskN。盘号 dd 前重新确认。
- 用 raw rdiskN 不用 diskN（快很多）；写之前用 diskutil info diskN 确认 Device Location 是 External、Removable Media 是 Removable；内置 disk0/disk1 绝不碰。
- 烧录会清空整卡，完成后卡上出现 bootfs 分区，再进 Phase 2 拷 kit。

## Phase 2 的 WiFi/SSH 入口是 cloud-init，不是 kit 里的 wifi.conf

官方 Trixie 镜像用 cloud-init 预配：WiFi 和 SSH 的正确入口是 bootfs 根目录的两个文件，kit 里的 `wifi.conf` 不会被自动套用，只拷它开机连不上网。

- **`network-config`**（netplan v2）：`network:` → `version: 2`，`wlan0:` 下 `dhcp4: true`、`optional: false`、`access-points: {SSID: {password: ...}}`、`regulatory-domain: CN`。`optional: false` 把 wlan0 设为 required——否则 cloud-init 不等网卡就绪就往下走，依赖网络的首启步骤拿不到网；国内 2.4G 设 `regulatory-domain: CN`。
- **`user-data`**（`#cloud-config`）：设 `hostname`（方便开机后靠 mDNS/扫描定位）、`ssh_pwauth: true`、`ssh_authorized_keys` 注入运维公钥、`packages: [openssh-server]`、`runcmd` 里 `systemctl enable --now ssh`。这样开机后能免密 SSH 接管，不必接键盘显示器。
- **只在首次启动应用**：cloud-init 这两个文件仅第一次开机生效。烧完但没开过机的卡仍是首次启动，此时写入来得及；设备一旦 boot 过，再改 bootfs 文件不会重放。配置必须在交付开机之前写完。
- 覆盖前 `cp` 备份原始文件为 `*.orig`；SSID/密码/公钥从凭据文件读入内存拼好再写，任何回显打码。

## bootfs 空间不够放完整 kit：裁 optional 并同步 MANIFEST

bootfs 只有约 500 MB（拷完核心 kit 后可用约 400 MB），完整 kit 解压约 736 MB，其中 `kit/optional/` 约 724 MB（主要是离线依赖包）。整包拷进去必然塞爆。

- 只拷核心 kit（约 13 MB / 19 文件）进 `zero01-kit/`，`kit/optional/` 不上卡。
- 删掉 optional 后必须从 `MANIFEST.sha256` 同步移除对应行，再重跑清单校验（容器 `sha256sum -c` / Mac `shasum -a 256 -c`），不符数必须为 0，别留核不上的条目。
- 离线依赖等开机联网后再补，不要为求齐全把 bootfs 塞满导致写卡失败。

## 收尾

- kit 拷进 bootfs 后重跑 shasum -a 256 -c MANIFEST.sha256，FAIL 必须为 0。
- 密码类配置（wifi.conf 等）任何回显都要打码。
- 只给用户一条命令 + 一句其余都弄好了，保持简短。