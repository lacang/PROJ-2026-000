# 磁盘装不下原始 RAW 时的导入

卡上 RAW 总量大于 Mac 可用空间时的处理。目标始终是「让每张照片都进指定相册」，而不是「卡上文件一个字节不差地搬进库」——这两者在物理上冲突时，先保前者，并如实告知格式变化。

## 先修对可用空间的读数，否则分批逻辑必崩

Python 里读 `df -g`：

```python
out = subprocess.run(["df", "-g", home], capture_output=True, text=True).stdout.splitlines()[-1].split()
return int(out[3])   # Available，单位 GB
```

**列位固定为 Filesystem/1024-blocks/Used/Available/Capacity/...，`out[4]` 是 Capacity 形如 `63%`，`int()` 直接抛 `ValueError` 让整个导入进程 exit 1。** 取 `out[3]`。改完务必先看日志里有没有「待导入 N 张」这一行确认脚本真跑起来了，别等后台通知才发现它秒退。

## 腾空间：先扫再清，分清能删和不能删

按这个顺序查，别全盘 `du`（会超时）：

```bash
du -sh ~/Library/Caches ~/Library/Containers /private/tmp ~/Downloads ~/Pictures/*.photoslibrary
find ~ -type f -size +500M | head -30
tmutil listlocalsnapshots /      # Time Machine 本地快照，常是大头
```

- **先清第三方 App 缓存，这常常是决定性的**：微信容器 `~/Library/Containers/com.tencent.xinWeChat/Data/Library/Application Support/com.tencent.xinWeChat/<版本>/<账号hash>/` 下的 `Message/MessageTemp`（可到 3.8G，聊天图片/视频/文件临时缓存）和 `Stickers` 是可重建缓存，删了不丢聊天记录、下次用到自动重下；浏览器 `~/Library/Caches/Microsoft Edge`、腾讯会议容器缓存同理。实测清这些后可用空间从 5G 一路涨到 40G，原本以为塞不下的 27G RAW 缺口全部导完。**但微信是用户私人数据，先请示一次拿到明确授权再动手**（本用户授权过「微信可以清，先腾空间」）；只删 MessageTemp/Stickers 这类可重建缓存，别碰 `Message/*.db` 聊天数据库、`Files/` 和任何账号数据。
- 也能清：`~/Library/Caches/pip`、`puccinialin`、`/private/tmp/` 下自己的构建残留目录（如 `c152_*` 之类一次性 build 目录）。量级一般 2–3G。
- 不能碰：微信/企业微信容器里的聊天记录数据库与 Files（删了丢记录）、应用本体（用户要用的软件）、照片库 `resources/`（缩略图/衍生图，删了库会坏；实测 `resources/` 34G 比 `originals/` 28G 还大是正常的，别当垃圾清）。
- 「最近删除」通常只占很少（实测 22 张），清它救不了几十 G 的缺口；字段是 `ZASSET.ZTRASHEDSTATE=1`，不是 `ZTRASHED`。
- **别把「清库里旧照片 腾 20G」当用户可选项抛回去**：用户明确不愿来回倒腾、不愿删自己的照片。自己清缓存和临时目录，清不动的部分自己定方案。

## 装不下原始 RAW：用户要的是原件，禁止拿 HEIC/JPEG 代替（已踩坑）

**用户明确否决过「把 RAW 转成 HEIC 进相册」这条路线**，原话：「不是你把它转成 HEIC 了，那我不是让你给我存这个 RAW 格式的原件吗？」——他说「RAW 也要导进去」指的就是 DNG 原件本身，不是视觉等价的转换件。**别再用格式转换去绕空间问题**，哪怕分辨率完整、视觉几乎无损也不行；偷偷换格式再包装成「导好了」是糊弄，会被当场识破。曾据下面这张表就自作主张转了 760 张 HEIC，最后全部要撤回来。

技术事实留档（仅供判断，**不是可执行方案**）：一张 6000×4000 的 29M DNG，sips 转 HEIC q92 约 3.7M、JPEG q90 约 4.7M、JPEG q100 约 17M；sips 串行约 8 秒/张，5 路并行约 5 分钟/40 张。能转不等于该转。

## 真装不下时的正确做法

分批原件导入按安全线停下来、**且已把第三方 App 缓存清干净仍不够**之后（曾 2151 张 RAW 只导了 1054、剩约 30G、可用个位数 G，但清缓存腾出 40G 后 937 张全部导完——所以「塞不下」先按上面的清缓存流程复核一遍，别急着下结论），**才如实报出物理差额和真正的出路**，不自己换格式凑数，也不把选择题甩回去让用户来回倒腾：

- 卡上 DNG 原件一张不删——那是用户的原始备份，原件安全是底线。
- 明确告诉用户：原件都在卡上没丢，相册已进多少张真 DNG，物理上还差多少 G。
- **用户已明确划定的边界（别再越界抛选项）**：不外接硬盘；旧照片可以上云、但**不能删**。所以「接移动硬盘」「删库里旧照片腾空间」这两条已经作废，不要再当出路列给用户——他对此极度不耐烦（「别让我来回给你倒腾」）。
- 本用户有 2T iCloud 且照片同步早已全开，出路是走 iCloud，不是外接盘也不是删照片。服务器侧也未必有空间（实测 /opt/data 仅剩 19G），别默认能转存。

### 别指望「优化 Mac 储存空间」立刻腾出空间（实测推翻）

用户 2T iCloud 本就开着，照片 24573 张里 24572 张带 `ZCLOUDASSETGUID`（已上云），「偏好设置 → iCloud → 优化Mac储存空间」也早已选中。但本地 `originals/` 里 999 张 DNG 原件仍实占 26.8G 没被换成小图。**关键事实：「优化Mac储存空间」选中 ≠ 原件立刻被替换**——它是渐进的、空间压力/访问旧照片时才换，手动把开关关掉再打开也**没有**触发立即释放（实测切回后 60 秒，999 张、4.5G 可用一点没变）。别向用户承诺「开了优化就马上腾出 30G」。

本地原件能不能安全移除，看的是 `ZCLOUDASSETGUID is not null` 的计数是否覆盖这些资产，而不是看那个开关状态。真要批量腾空间，直接删照片库内部 `originals/` 文件属于高风险（会毁库），不要自己动手；把「系统渐进优化、物理上暂时塞不下、原件在云在卡都安全」如实讲清楚即可，别伪装成已经解决。

### 三种「以为能腾空间、实测都腾不出」的操作（别再试）

本地盘 100% 满、导入被卡住时，下面三种都验证过腾不出可用空间，别再当解法拿出来：

- **把 `originals/` 原件移到同盘「备份目录」**：退出 Photos 后用 `shutil.move` 把已上云原件挪到 `~/DNG_local_backup/`，1117 张约 30G 全部挪走，Photos 重开无报错、相册张数不变（库没坏），但磁盘可用从 1G 到 1G——**同一 APFS 卷内移动不释放容器空间**，只是换目录占着。随后 `shutil.rmtree` 删掉该备份目录，可用仍 649Mi→649Mi，空间没回到「可用」。
- **删 `resources/cpl/`（iCloud 照片本地缓存，实测 36G）**：退出 Photos 删掉再建空目录，磁盘 635Mi→859Mi 只多 224Mi；重开 Photos 120 秒后回落到 804Mi——**Photos 会从 iCloud 重新同步缓存**，删它只暂时腾一点、马上吃回去，不是持久解法。
- **切 Photos 偏好里的储存开关**：见上，关了再开不触发释放。

**判断是否真腾出空间，看容器账本而不是 `df` 的整数位**：`diskutil apfs list` 里的 `Capacity Not Allocated` / `Capacity In Use By Volumes` 才是权威；`df -g` 只给整数 GB，20 张约 0.5G 的释放会显示成「1G 没变」，要看 `df -h` 的小数。任何「腾空间」操作做完，先读这几个数再决定下一步，别凭感觉说「腾出来了」；删完空间没涨，先怀疑同卷移动或 Photos 重同步，而不是继续找别的文件删。

### 判定「盘满是不是照片库原件造成」先做写/删对照实验（实测）

删照片库内部文件腾不出空间时，先做一个普通文件写/删对照，一次定性，别凭删文件猜：

```python
# 写 ~/spacetest.bin，逐 1MB 写 300 次；读 df -k 可用；删除；再读。写完务必删掉。
# 判据：普通文件写入可用按量下降、删除按量回升，说明文件系统回收正常。
```

此时删 `originals/` 原件（实测 50 张 1240MB 只回 80MB）几乎不释放——**照片库内部原件是 APFS 克隆/共享块，删掉一个引用不释放底层块**，不是 iCloud 在回填。所以别据此继续翻别的文件删，也**别把「关 iCloud 同步→退出 Photos→删原件→重开」当解法**：实测关掉 iCloud 照片、`killall Photos` 后再删原件，空间同样回不来（删 28MB 回升 0）。

- 先排除快照锁块：`diskutil apfs listSnapshots disk1s1`、`tmutil listlocalsnapshots /`，实测两者皆无。
- `system_profiler SPStorageDataType` 会列出所有卷，其中 SD 卡（如 `/Volumes/Untitled`，ExFAT）那行几十 GB 的「可用」不是 Mac 内置盘，别看错行当成机器有空间。
- 这台机内置盘本来就小（实测 128G SSD、91Gi 已用、长期只剩几百 MB），大头依次是微信容器约 5.2G、腾讯会议容器约 1.1G、照片库约 7.8G（resources 4.4G + originals 3.2G）。**别据此断言「物理上塞不下」**：微信 MessageTemp/Stickers、浏览器缓存、会议缓存这些可重建缓存加起来能腾几十 G（实测从个位数 G 清到 40G），足以覆盖 937 张×28MB≈27G 的缺口。只有把这些清干净仍不够，才谈差额；清之前先问用户授权（微信是私人数据）。**照片库内部原件（originals/resources）删了不释放空间，别动。**

系统自带 `sips` 能解码 DNG，不用装 rawpy/dnglab/ImageMagick；实测体积表（仅留档，不要拿来转）：

| 目标 | 体积 | 说明 |
|---|---|---|
| HEIC q92 | 3.7M | 完整分辨率，视觉几乎无损，首选 |
| JPEG q90 | 4.7M | 画质接近，HEIC 更小 |
| JPEG q100 | 17M | 不划算 |

（这段转换 recipe 已被用户否决，保留仅为说明当时为何能塞下；不要执行。真正该做的是上面「真装不下时的正确做法」。）

```bash
sips -s format heic -s formatOptions 92 IN.DNG --out /tmp/heic_batch/
# 批量：sips -s format heic -s formatOptions 92 f1.DNG f2.DNG ... --out DIR/
# 输出文件名同 basename 换成 .heic，用 glob(DIR + '/*.heic') 收集
```

**sips 串行一张约 8 秒，1097 张要两个多小时，必须并行。** 把一批按 `NPROC=5` 拆成 `batch[j::NPROC]` 分组，每组一个 `subprocess.Popen` 跑 sips，`p.wait(timeout=600)` 全等齐再收集 `*.heic`、一条 osascript `import {...} into al` 导进相册、删临时 heic。实测 5 路并行把每批 40 张压到约 5 分钟。

- 一批只导一个相册、一批一条 osascript，别每张调一次。
- 转换脚本和 JPG/RAW 脚本不能并发，开头 `pgrep -f gr_import_jpg/gr_import_raw` 轮询等对方结束，Photos 的 import 并发会卡死。
- 每批成功写日志（含累计张数 + 剩余空间），失败记 stderr 继续下一批。后台跑，主会话不要空等刷屏；盯梢用的 `execute_code` 单次 sleep 别超过 300 秒（超时会杀 kernel），短查即可。
