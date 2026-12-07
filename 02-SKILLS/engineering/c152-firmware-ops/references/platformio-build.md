# PlatformIO 工具链离线手装与编译（C152 greenfield）

适用：`platform=espressif32@6.12.0` + `framework=arduino` 的 PlatformIO 工程，`pio run` 卡在 `Tool Manager: Installing espressif/toolchain-* ... Downloading 0%`。

## 环境与关键路径

- PIO core：`/opt/data/home/.platformio/penv/bin/pio`
- 核心目录：`/opt/data/home/.platformio`（`export PLATFORMIO_CORE_DIR=...`）
- 包目录：`/opt/data/home/.platformio/packages/<包名>/`
- URL 记录：`/opt/data/home/.platformio/.cache/http/`（grep 工具链名拿到真实 release URL）
- 暂存：`/opt/data/cache/scratch/`

## 拿真实下载 URL

```sh
grep -raoE 'https?://[^"[:space:]]*toolchain-xtensa-esp32s3[^"[:space:]]*' /opt/data/home/.platformio/.cache/http | head -3
```

得到形如 `https://github.com/ivankravets/pioreg-ci-mirror/releases/download/toolchain-xtensa-esp32s3-linux_x86_64/<hash>-toolchain-xtensa-esp32s3-linux_x86_64-8.4.0+2021r2-patch5.tar.gz`。版本串里的 `+` 在 URL 里写成 `%2B`。

## 镜像下载 + 手装（xtensa 为例；riscv32 把名字换掉重做一遍）

```sh
cd /opt/data/cache/scratch
URL="https://ghfast.top/https://github.com/ivankravets/pioreg-ci-mirror/releases/download/toolchain-xtensa-esp32s3-linux_x86_64/d7df880-toolchain-xtensa-esp32s3-linux_x86_64-8.4.0%2B2021r2-patch5.tar.gz"
curl -sL "$URL" -o toolchain-xtensa-esp32s3.tar.gz
tar tzf toolchain-xtensa-esp32s3.tar.gz >/dev/null 2>&1 && echo 完整   # 完整性判据，别用大小

cd /opt/data/home/.platformio/packages
rm -rf toolchain-xtensa-esp32s3 && mkdir -p toolchain-xtensa-esp32s3
tar xzf /opt/data/cache/scratch/toolchain-xtensa-esp32s3.tar.gz -C toolchain-xtensa-esp32s3
printf '{"name":"toolchain-xtensa-esp32s3","version":"8.4.0+2021r2-patch5","spec":{"owner":"espressif","name":"toolchain-xtensa-esp32s3","requirements":"8.4.0+2021r2-patch5"},"type":"tool"}\n' > toolchain-xtensa-esp32s3/.piopm
```

## `.piopm` 清单的两个坑（PackageSpec）

- 缺 `spec` 键 → `KeyError: 'spec'`。
- `spec` 里写 `version` → `TypeError: PackageSpec.__init__() got an unexpected keyword argument 'version'`。`PackageSpec` 的字段是 `raw/owner/id/name/requirements/uri`，版本必须写进 `requirements`，不是 `version`。
- 顶层 `version` 字段保留，但要和 `spec.requirements` 一致。

## 编译

```sh
cd <工程目录>
export PLATFORMIO_CORE_DIR=/opt/data/home/.platformio
/opt/data/home/.platformio/penv/bin/pio run -e m5stack-stopwatch
```

## framework 包（platformio registry）：curl 下载被拒，给 PIO 进程挂代理

工具链之外，PIO 还要下 `framework-arduinoespressif32`（platform.json 要求 `~3.20017.0`，实际解析到 `3.20017.241212+sha.dcc1105b`）。这类包在 `dl.registry.platformio.org`，**不能用 curl 手动下**——直接请求返回 403，正文写 "This download method is not supported. Please use PlatformIO Core"，带 UA 也一样。只能让 PIO 自己的下载器下。

PIO 自带下载器直连也可能卡 0%（下载缓存 tmp 长时间不涨）。此时给 PIO 进程挂代理环境变量，它的下载器就能走通：

```sh
export http_proxy=http://127.0.0.1:7890 https_proxy=http://127.0.0.1:7890
export HTTP_PROXY=http://127.0.0.1:7890 HTTPS_PROXY=http://127.0.0.1:7890
rm -f /opt/data/home/.platformio/.cache/downloads/*.lock /opt/data/home/.platformio/.cache/downloads/tmp*
/opt/data/home/.platformio/penv/bin/pio run -e m5stack-stopwatch
```

判据：下载缓存 tmp 文件大小持续增长（实测约 300KB/s）。这与 GitHub release CDN 的坑要分开记——release CDN 挂 7890 仍只有 ~20KB/s、得用 ghfast 镜像手装；platformio registry 的包 curl 一律 403。

**registry 代理也失效时的兜底（2026-11-30 实测成功）：上游源码手装 framework。** 挂 7890 后 PIO 下载器仍可能 `RemoteDisconnected` → `Looking for another mirror...` → 永久 0%。此时从上游 `espressif/arduino-esp32` 对应提交取源码，注册成本地包：

```sh
# 3.20017.0 对应上游提交 dcc1105b；ghfast 的 github.com/archive 形式实测 ~1.6MB/s
curl -sL 'https://ghfast.top/https://github.com/espressif/arduino-esp32/archive/dcc1105b.tar.gz' -o arduino-esp32.tar.gz
cd /opt/data/home/.platformio/packages && rm -rf framework-arduinoespressif32 && mkdir framework-arduinoespressif32
tar xzf /opt/data/cache/scratch/arduino-esp32.tar.gz -C framework-arduinoespressif32 --strip-components=1
/opt/data/tools/pio-venv/bin/python - <<'PY'
from platformio.package.meta import PackageMetadata, PackageSpec
PackageMetadata(type="tool", name="framework-arduinoespressif32", version="3.20017.0",
    spec=PackageSpec(owner="platformio", name="framework-arduinoespressif32", requirements="~3.20017.0")).dump("/opt/data/home/.platformio/packages/framework-arduinoespressif32/.piopm")
PY
```

仓库自带 `package.json`（version 2.0.17），不用改。这样 `pio run` 的 PACKAGES 段会显示 `framework-arduinoespressif32 @ 3.20017.0 (2.0.17)` 并正常编译。**代价是可复现性：这不是官方 registry 包字节，交付证据里必须标注来源与源码包 SHA-256，不能声称与官方包逐字节一致。**

M5 库（M5Unified/M5GFX/M5PM1/M5IOE1）由 PIO 走 `git clone`。GitHub 直连会偶发 `GnuTLS recv error (-110)`；单次作用域的 git 镜像也可能 `fetch-pack: unexpected disconnect while reading sideband packet`（实测挂 7890 也断）。

**更稳的正解：库 tarball 手装到本地 + 改 lib_deps 为版本号**（2026-11-30 实测一次编译通过）。git 镜像仅作备选：

```sh
export GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=url.https://ghfast.top/https://github.com/.insteadOf GIT_CONFIG_VALUE_0=https://github.com/
/opt/data/home/.platformio/penv/bin/pio run -e m5stack-stopwatch
```

手装步骤：

```sh
# tag 注意：M5Unified/M5GFX 是 0.3.1（无 v 前缀，v0.3.1 返回 14 字节错误页）；M5PM1 1.0.7 / M5IOE1 1.0.9
cd /opt/data/cache/scratch && mkdir -p libs
for spec in 'M5Unified 0.3.1' 'M5GFX 0.3.1' 'M5PM1 1.0.7' 'M5IOE1 1.0.9'; do
  set -- $spec
  curl -sL "https://ghfast.top/https://github.com/m5stack/$1/archive/refs/tags/$2.tar.gz" -o "libs/$1.tar.gz"
  tar tzf "libs/$1.tar.gz" >/dev/null 2>&1 && echo "$1 完整" || echo "$1 损坏重下"
done
cd /opt/data/home/.platformio && mkdir -p lib
for repo in M5Unified M5GFX M5PM1 M5IOE1; do
  rm -rf "lib/$repo" && mkdir -p "lib/$repo"
  tar xzf "/opt/data/cache/scratch/libs/$repo.tar.gz" -C "lib/$repo" --strip-components=1
done
```

然后把 `platformio.ini` 的 `lib_deps` 从 git URL 改成版本号，并加 `lib_extra_dirs`：

```ini
lib_extra_dirs = /opt/data/home/.platformio/lib
lib_deps =
  M5Unified@0.3.1
  M5GFX@0.3.1
  M5PM1@1.0.7
  M5IOE1@1.0.9
```

- M5GFX tarball 约 50MB（含字体资源），ghfast 下要 ~20s，别当损坏。
- 库自带 `library.json`/`library.properties`，**不要手写同名文件覆盖**（会丢依赖声明），直接用解压出来的。

## 其他坑

- `toolchain-riscv32-esp` 在 platform.json 标 `optional: true`，但 PIO 仍强制下载；必须同样镜像手装，否则卡在它 0%。
- 清下载锁：`rm -f ~/.platformio/.cache/downloads/*.lock ~/.platformio/.cache/downloads/tmp*`。
- 杀卡住的编译进程用显式 PID：`kill -9 <pid>`。`pkill -f '<工具名>'` 会匹配到自己所在的 shell 命令行导致自杀（退出 143）；`ps aux | grep '<名>' | xargs kill -9` 同理——grep 会匹配到含该字符串的当前 shell 命令行，xargs 把 shell 也杀了（退出 -9）。一律先拿 PID 打印核对，再单独 kill。
- `tool-esptoolpy`（platform.json 要 `~2.40900.0`，解析到 `2.40900.250804`，对应上游 esptool v4.9.0）：registry 直连慢。用 ghfast 拉上游源码手装更稳——`https://ghfast.top/https://github.com/espressif/esptool/archive/refs/tags/v4.9.0.tar.gz`（约 5.9MB），解压到 `packages/tool-esptoolpy/`（`--strip-components=1`），`.piopm` 写 `spec.owner=platformio`、`type=uploader`、`version=2.40900.250804`、`spec.requirements=~2.40900.0`。库里已有的那份 `/opt/data/home/.platformio/tools/tool-esptoolpy` 是 v5.3.0 且缺 rich_click，别拿来复用。
- 验证成功的绿色基线（2026-11-30，commit `fa21e29`）：exit 0 / 202.63s，产物 `firmware.bin` 550768 B、`bootloader.bin` 15104 B、`partitions.bin` 3072 B。日志只给 `--flash_size 16MB`，**没有全量刷写地址映射**，不要从常识推断 bootloader/app 偏移写进交付。
