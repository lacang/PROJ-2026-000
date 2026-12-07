# ADV 电子宠物外观重画工作流（仅绘制，不动逻辑）

自用固件可直接用原厂 IP 形象，不必替身；用户明确不接受版权顾虑时不分发即可。

1. 动手前 `stat` 目标 .cpp 两次、间隔 10 秒，确认上一轮 agent 已停手，在最新代码上改。
2. 只改 `adv_ui/src/app_pet.cpp`（绘制函数：drawEyes / drawMouthAt / drawAccessoryAt / drawAgumon / drawMametchi / drawLinePuppy / drawXiaoye / drawPet / petDraw）；`app_pet.h`、pages.cpp、main.cpp、菜单、状态机、存档、数值衰减一律不动。
3. 同步：`cp adv_ui/src/app_pet.cpp adv_sim/src/app_pet.cpp`，两份 md5 必须一致。
4. `cd adv_sim/sim && bash build_pet.sh`：编译 + 逻辑测试 + 240x135 越界审计。hintBar 文案过长是越界高发点（"选动作""换种类" 会溢出，缩成 "选""换"）。
5. 截图在 `adv_sim/sim/out_pet/`；用 `python3 tools/upscale.py in.png out-4x.png 4` 放大后必须自己做 vision 自查：像不像 IP、超大眼+高光、占屏高 55–65%、有无越界错位。
6. 四形象 showcase 可在 sim harness（pet_render.cpp）里 `petSimForceState(0)` + 循环 `petSimSetSpecies(i)` 出图，不改固件代码。
7. 真机编译：`cd adv_ui && /opt/data/tools/pio-venv/bin/pio run`（pio 不在 PATH，用绝对路径），确认 `[SUCCESS]`。
8. 交付：本地 dist 包 + 截图 + 编译结果 + md5；FW 页不动。

视觉经验：宠物目标占屏高约 65%；浅色口鼻超过脸宽一半会盖住脸颊显胖；开心态别用细小弧线当眼睛（会读成小点），用大圆眼+双高光+眉弧；线条小狗描边用「黑底椭圆 + 白内芯椭圆」得到 2px 黑线，歪头靠眼高低差+鼻子偏移；尾巴别画尖三角（像尖刺），用相邻两个椭圆更圆润。
