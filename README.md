# Pygame 植物大战僵尸塔防小游戏（lcw）

## 项目简介（Introduction）
基于 Python + pygame 实现的塔防小游戏。玩家在网格战场上布置植物，收集阳光经济，抵御普通僵尸、远程小怪与 BOSS 的分批进攻，直到消灭全部敌人获得胜利。

## 技术栈（Tech Stack）
- 语言：Python 3
- 图形游戏库：pygame
- 素材：本地 PNG / JPG 图片资源

## 功能模块（Features）
- **战场设定**：800×600 窗口，5 行 × 9 列网格，60 FPS
- **植物系统**
  - 向日葵（50 阳光）：周期产出阳光
  - 豌豆射手（100 阳光）：向同行敌人发射豌豆攻击
  - 坚果（50 阳光，600 HP）：高血量防御型植物，阻挡僵尸前进
- **敌人系统**
  - 普通僵尸（80 HP）：沿网格行向左推进，靠近植物后发动攻击
  - BOSS 僵王（1000 HP）：高血量敌人单位
  - 僵王小子（250 HP）：移动较快，并向植物发射子弹
- **经济系统**：阳光作为资源，用于购买和放置植物
- **波次进攻**：共 100 只普通僵尸、10 个 BOSS、3 个远程小怪，分批刷新
- **胜负判定**：防线被突破则游戏结束；清空全部敌人则胜利

## 运行方式（Getting Started）
1. 安装依赖：

```bash
pip install pygame
```

2. 将全部素材图片保留在主程序同目录下。
3. 运行主程序：

```bash
python zhiwudazhan.py
```

## 目录结构（Directory）
- `zhiwudazhan.py`：游戏主逻辑（植物、敌人、子弹、阳光、网格与战斗循环）
- 图片素材：`grass_bg.png`、`zombie.png`、`wallnut.png`、`drboss.png` 等
- `README.md`：项目说明文档

## 操作说明（Controls）
- 鼠标点击顶部植物按钮选择植物类型
- 在战场网格内点击，放置已选中的植物
- 点击阳光粒子收集阳光；关闭窗口退出游戏

## 待完善（TODO）
- 补充缺失素材：sunflower.png、peashooter.png、pea.png、zombie_kid.png（当前缺失时以灰色占位框显示）
- 增加关卡难度选择与计分界面
- 完善操作提示与游戏内帮助说明

## Topics 建议
`python` `pygame` `game` `tower-defense` `2d-game`
