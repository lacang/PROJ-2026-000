# 无 root 容器里装并跑桌面 GUI 程序（无头）

适用：用户甩来一个「解压双击就能用」的桌面程序要装到服务器上（首例 musicdl-gui，PyQt5 音乐下载器；同类还可能是 PySide / tkinter 小工具）。容器 uid 是普通用户、没有 sudo、`apt-get` 列表是空的。

## 0. 先判它是什么形态，再动手

- 看仓库 `language` + `requirements.txt` + 入口脚本：`curl -x http://127.0.0.1:7890 https://api.github.com/repos/<o>/<r>/contents/`，`head -30 README.md`。`PyQt5`/`PySide6`/`tkinter` 就是**桌面 GUI**：在服务器上能装、能跑，但**没人能看到窗口、点不了**。Windows 打包的 exe 更不能装。
- 别装完就报「装好了等你用」。装完能跑通后直接告诉用户两句话：图形界面在服务器没法点；要么套个网页入口，要么让用户报歌名/关键词由我跑命令行。用户要的是能用，不是进程活着。
- 后台引擎（如 musicdl 本体）往往可以脱离 GUI 直接调用，验收和后续落地都走 CLI，GUI 只是外壳。

## 1. 建 venv：系统 Python 太新时用 uv 换版本

系统 `python3` 是 3.14 时 PyQt5 没有 wheel（pip 要么编译失败要么找不到）。

```bash
cd /opt/data/apps/<app>
export HTTPS_PROXY=http://127.0.0.1:7890 HTTP_PROXY=http://127.0.0.1:7890
uv venv --python 3.12 .venv          # uv 自己下解释器（走代理）
uv pip install --python .venv/bin/python -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt
```

## 2. 缺 libGL / libEGL：不 root，自己扒 deb 解到本地目录

症状：`QT_QPA_PLATFORM=offscreen` 跑 PyQt 仍报 `libGL.so.1: cannot open shared object file`；`ls /usr/lib/x86_64-linux-gnu | grep -i ^libGL` 一个没有；`apt-get download` 报 `Unable to locate package`（apt 列表空，且 update 写不了 `/var/lib/apt`）。没有 sudo，别在这上面耗。

直接从 Debian 池子取 deb、解压到程序目录下的 `syslibs/`，运行时 `LD_LIBRARY_PATH` 指过去：

```bash
mkdir -p /opt/data/cache/scratch/debs && cd /opt/data/cache/scratch/debs
curl -s http://deb.debian.org/debian/pool/main/libg/libglvnd/ | grep -oE 'href="(libgl1|libglvnd0|libglx0|libegl1|libgles2|libopengl0)_[^"]*amd64\.deb"' | cut -d'"' -f2 | sort -u \
  | while read f; do curl -s -O http://deb.debian.org/debian/pool/main/libg/libglvnd/$f; done
mkdir -p /opt/data/apps/<app>/syslibs
for f in *.deb; do dpkg-deb -x "$f" /opt/data/apps/<app>/syslibs; done   # 没有 dpkg-deb 就 ar x + tar xf data.tar.*
```

- 版本号别手写猜：`grep` 池子目录列表的 `amd64.deb` 链接最稳（trixie 上是 `1.7.0-3+b1`）。
- 运行：`LD_LIBRARY_PATH=/opt/data/apps/<app>/syslibs/usr/lib/x86_64-linux-gnu QT_QPA_PLATFORM=offscreen ...`。
- 缺别的 .so 同样处理：先 `ldd <二进制> | grep 'not found'` 或直接读报错里的库名，按包名去 `/debian/pool/main/<首字母>/<包名>/` 抓。

## 3. 无头验证：rc=124 才算活着

```bash
cd /opt/data/apps/<app>
LD_LIBRARY_PATH=... QT_QPA_PLATFORM=offscreen timeout 12 .venv/bin/python <入口>.py > /tmp/run.log 2>&1; echo exit=$?
```

- `exit=124`（被 timeout 杀）＝ 窗口起来了没崩；`exit=0` 或 1 带 traceback ＝ 起不来。
- 只验「起得来」不够，再拿后台引擎跑一次真实功能才算装好（见下）。

## 4. musicdl 本体调用（musicdl-gui 的后端）

```python
from musicdl.musicdl import MusicClient
cfg = {'search_size_per_source': 3, 'work_dir': '/tmp/out'}
c = MusicClient(music_sources=['NeteaseMusicClient', 'KuwoMusicClient', 'MiguMusicClient'], init_music_clients_cfg=cfg)
r = c.search('周杰伦 晴天')          # {源名: [SongInfo...]}
c.download({'KuwoMusicClient': [r['KuwoMusicClient'][0]]})
```

- 源类名：`NeteaseMusicClient` `QQMusicClient` `KuwoMusicClient` `KugouMusicClient` `MiguMusicClient` `QianqianMusicClient` 等。
- `search` 返回 `{源: [SongInfo]}`；`download` 收同形状的 dict（可只挑一条）。输出**不认 cfg 里的 work_dir**，实际落在 `<当前目录>/musicdl_outputs/<源>/<日期 关键词>/`，每条一首（酷我给了 55MB 的无损）+ 同目录 `search_results.pkl` / `download_results.pkl`。判定下载成败看这个目录，别因为 `/tmp/out` 不存在就误报失败。
- 进度条、tqdm 日志会把 `| tail` 挤成一行，把 stdout 重定向到文件再读。

## 5. 落地给用户的两条路（装完就提）

1. 套个网页入口（前端搜歌 → 后端调上面这段 → 下载链接），用户手机浏览器点开就能用；
2. 不套网页：用户报歌名，我跑 CLI 下好发文件。

默认先问一句选哪个，别自己搭大工程也别把「装好了」当交付。
