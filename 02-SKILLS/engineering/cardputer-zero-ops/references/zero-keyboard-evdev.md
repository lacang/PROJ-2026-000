# Cardputer Zero 键盘：设备树键表与 evdev 取证

按键盘逻辑改应用（方向键、PTT、菜单导航）之前，先把键表读出来，别猜。

## 硬件与设备节点

- 键盘是 `/dev/input/event3`（name `tca8418c`，I2C 1-0034，5 行 × 10 列）。能力位表：`sudo -n cat /sys/class/input/event3/device/capabilities/key`（小端 64 位字倒序打印，按位解出 keycode 集合）。
- 设备树节点：`/sys/firmware/devicetree/base/soc/i2c@7e804000/tca8418@34/`，属性名直接列目录可见：
  - `linux,keymap`（基础层）、`linux,keymap1`（Shift 层）、`linux,keymap2`（Fn 层），每条 4 字节大端：`row<<24 | col<<16 | keycode`。
  - `fn-button-code`、`sym-button-code`、`shift-button-code`：值为 `row<<4 | col` 编码。实测 fn=0x42(r4c2)、sym=0x43(r4c3)、shift=0x41(r4c1)。
  - `fn-led-gpio`、`tables-sel-led-*`、`keypad,num-rows/cols`。
- 解析脚本（ssh zero 上跑 python3，设备自带 python3-evdev，容器里没有）：

```python
import struct
p='/sys/firmware/devicetree/base/soc/i2c@7e804000/tca8418@34/'
for kmi in ['linux,keymap','linux,keymap1','linux,keymap2']:
    km=open(p+kmi,'rb').read()
    print(kmi)
    for i in range(0,len(km),4):
        e=struct.unpack('>I',km[i:i+4])[0]
        print('r%d c%d -> %d'%((e>>24)&0xff,(e>>16)&0xff,e&0xffff), end=' | ')
```

## 实测键位（0.4.8 时期零号机）

基础层（不打 Fn）：
- r4：c0=ESC(1)、c1=Shift(42)、c2=Fn→389 KEY_DVD、c3=Sym→383 KEY_CD、c4=1(2)、c9=TAB(15)
- r0：`2 3 4 5 6 7 8 9 0` → keycode 3..11，c9=BACKSPACE(14)
- r1：QWERTYUIOP（16..25）；r2：ASDFGHJKL；+ENTER(28)
- r3：c0=LEFTCTRL(29)、c1=LEFTALT(56)、c2..c8=ZXCVBNM（44..50）、c9=SPACE(57)

Fn 层（`linux,keymap2`）方面：
- **方向键：F(103 UP)、Z(105 LEFT)、X(108 DOWN)、C(106 RIGHT)**，即 Fn+F/Z/X/C。
- Fn+1..9/0 出 F2..F10 一类（r0 行 60..68、111），Fn+Q..P 出媒体键，Fn+A.. 出亮度/音量/HELP，r3c6..c8=INSERT/END/PAGEDOWN。
- 应用里用的 F7/F8/F9 都在这层（Fn+数字），所以「按住 Fn 说话」和 Fn 组合键会互斥，录音态要吞掉其它键。
- Shift 层（`linux,keymap1`）：符号 + 小数字键盘（r2 → KP0..9）。

关键不确定项：设备树把 Fn 位映成 389，但**驱动有可能只把它当层切换、不向 evdev 上报 389**。能力位里有 389 只说明 keymap 引用了它，不算证据。动手前先抓一次：

```bash
# 起 300 秒抓取（写文件，不要 nohup 链）
ssh zero 'cat > /tmp/fncap.py' <<'EOF'
import evdev, time
dev = evdev.InputDevice("/dev/input/event3"); t0=time.time()
with open("/tmp/fncap.log","w") as f:
    while time.time()-t0 < 300:
        for ev in dev.read():
            if ev.type==1: f.write("%.2f code=%d val=%d\n"%(time.time()-t0,ev.code,ev.value)); f.flush()
EOF
# 起后台（ssh 里 setsid nohup python3 /tmp/fncap.py ...），然后请用户单按 Fn、再按 Fn+Z
```

然后 `ssh zero cat /tmp/fncap.log`：有 `code=389` 的 1/0 成对事件，说明 Fn 能被应用读到，可直接当 PTT；完全没有 389 就写「Fn 被驱动吞掉」，改走 Sym(383) 或其它角键，并把实际抓到的码写进报告。

天枢（zero.py）自己读 evdev、不走系统输入法：所有键位判断都在 `key(code, value)` 里，`E.KEY.get(code)` 取名字后 `k[4:]` 去掉 `KEY_` 前缀（`LEFTCTRL`、`UP`、`DUO`…）；`overlay` 分支在修饰键分支之前，所以菜单态要先拦键。

## 交互设计规则（用户口径）

- **进了菜单/选择/阅读这类不用打字的上下文，不要再要求按 Fn**：把裸键 Z/X/C/F 直接当左/下/右/上，同时保留原 UP/DOWN/LEFT/RIGHT；打字态不动，字母仍是字母。
- 按住说话这类 PTT 优先给角上容易按到的键。**PTT 不要绑 Ctrl**（用户嫌 LeftCtrl 不顺手），第一顺位是 Fn，Fn 抓不到再走空格：长按（>0.25 秒）起录、短按仍是空格字符，拼音候选在时短按选字、长按说话，草稿非空也能按。换键时去掉老 Ctrl 而不是保留，`README.md`、界面提示、`check_keys.py` 期望一起改。
- 天枢 `zero.py` 的 `PTT = ("LEFTCTRL", "DVD")`：设备树里基础层 Fn 键（r4c2）映成 389 KEY_DVD，所以元组里的 `DVD` 就是 Fn——先抓一次 evdev 确认 389 有没有上报，能上报就把 LEFTCTRL 摘掉只留 Fn 侧；不上报再换空格。录音起在 `key()` 的 `k in PTT` 分支并记 `ptt_key = k`，录音态只放 Esc 取消、吞其它键。
- 改完必须离线注入测试（monkeypatch 录音、喂 `key(code,value)`）：菜单裸键移位、新键按下起录/松开 finish、老键不受影响、输入态打字母仍进草稿；再构建部署、核 sha256 与设备端源码。
