# LIGHT UP CHRISTMAS EVE

**Topic / 话题标签：** 圣诞节

**Recommended line / 推荐语：**
Drag the light string to connect every house in color order and light up the whole street before midnight.

## How to Play

It is Christmas Eve, 11:47 PM, and the whole street has gone dark. You have one roll of light string and eight streets to save before midnight.

1. Tap **START**, then drag the light string from the POWER pole to the first glowing house.
2. Follow the **color order** shown at the top of the screen — the next house always pulses with a white ring, and the hint names its color.
3. Your wire is drawn exactly where your finger goes, so route it carefully: **wires must never cross** (a tangle sparks and the wire springs back), and **your string is limited** — watch the LIGHT STRING meter. Run out and you can retry the wire or rewind the whole level.
4. Every connected house lights its windows with warm light and rings a bell note, climbing the scale as the street wakes up.
5. Clear all **8 levels** (3 houses growing to 9 houses plus the Grand Tree) to light the whole street under fireworks. Earn up to **3 stars per level** for short, clean routes with few retries — 24 stars in total.
6. **Unplug** undoes the last house, **Rewind** restarts the level, and the sound toggle mutes the bells. One finger (or mouse) is all you need; a full run takes about 2–3 minutes.

## 中文说明（给提交者看，游戏内为全英文）

- 玩法：拖动灯线从电源杆出发，按顶部颜色顺序逐户连接房子；线不能交叉、总长度有限，点亮一户窗户透暖光并响铃铛音阶。
- 8 关递进：3 户 → 9 户 + 中央圣诞树；失败（交叉弹回 / 线长耗尽）可重试当前线或重绕本关；通关整街点亮 + 烟花结算 + Play Again。
- 评级：按用线长度与重试次数每关 1–3 星，总计 24 星。
- 技术：单文件 `index.html`，零外部依赖/零外部素材，Canvas 绘制 + WebAudio 程序化铃铛合成（泛音叠加，非单薄 beep）；竖屏移动端优先（390×844 / 360×800 自适应，DPR 上限 2）；粒子克制、无模糊滤镜，低帧率自动降级减粒子，保证 APP 端流畅。
- 定位区分：深蓝雪夜街道斜俯视的拖线连接解谜，与同批潜行/拖拽组装/听音复现/三路踩鼓在核心循环、配色、镜头与 UI 上均不同。
