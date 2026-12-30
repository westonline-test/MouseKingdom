# MouseKingdom

## 中文

《鼠鼠王国》（MouseKingdom）是一款用 **Unreal Engine 5.4 蓝图**制作的俯视角 2D 像素生存游戏。拿起叉子，在美食怪物的包围中生存，逐步解锁餐刀和勺子，最后挑战鼠博士。

- 前三关中，生存 90 秒或达到 8,000 分就会召唤本关 Boss。
- 第四关需要依次击败前三位 Boss，再迎战鼠博士。
- 游戏支持三个存档槽。新建存档会播放开场剧情，读档则直接返回主城。

**运行方式**　先安装 Git LFS，执行下方命令，再用 UE 5.4 打开 `MouseKingdom.uproject`。编辑器默认打开主菜单。要从启动动画开始，请打开 `Content/_MK/Maps/00_Logo` 并选择「独立游戏」。

## English

MouseKingdom is a top-down, 2D pixel-art survival game built with **Unreal Engine 5.4 Blueprints**. Start with a fork, fight through hordes of food monsters, and unlock a knife and spoon on your way to confront Dr. Mouse.

- In each of the first three stages, the boss appears after 90 seconds or at 8,000 points, whichever comes first.
- In the final stage, defeat the first three bosses in succession before taking on Dr. Mouse.
- The game has three save slots. A new game plays the opening cutscene. Loading a save takes you straight to the hub.

**Getting started**　Install Git LFS, run the commands below, then open `MouseKingdom.uproject` in UE 5.4. The editor opens the main menu by default. To start with the logo sequence, open `Content/_MK/Maps/00_Logo` and choose **Standalone Game**.

## 获取项目 / Clone

```bash
git lfs install
git clone https://github.com/westonline-test/MouseKingdom.git
cd MouseKingdom
git lfs pull
```

## 操作 / Controls

| 按键 / Key | 中文 | English |
| --- | --- | --- |
| WASD | 移动 | Move |
| E | 靠近 NPC 交谈或继续对话 | Talk to a nearby NPC or advance dialogue |
| F | 在主城选择武器 | Select a weapon in the hub |
| Esc | 跳过剧情，编辑器试玩时可能结束测试 | Skip a cutscene. In Play In Editor, this may stop the session. |
