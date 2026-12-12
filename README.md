# NULLSCAPE — 3D 移动原型

受 Roblox 游戏 **Nullscape** 启发的网页 3D 动作肉鸽技术原型。当前阶段专注于最基础、但必须扎实的部分：**悬浮平台、R15 风格角色、移动/跳跃手感、程序化动画、碰撞与第三人称镜头**。

![NULLSCAPE 默认游戏画面](./preview.png)

> 高角度观察悬浮平台：

![悬浮平台概览](./preview-overview.png)

---

## 当前实现

### 场景
- 一块 48 × 48 studs 的白色悬浮平台，带圆角、厚度、边缘冷色调和极简表面标记。
- 程序化天空盒（着色器天空穹顶）：蓝天渐变、太阳光晕、云层、地平线雾霭。
- 场景光照：主方向光 + 天空半球光 + 冷色补光，角色投射实时阴影和接触阴影。
- 可碰撞平台：顶面、侧面与边缘均参与碰撞；从边缘掉落会进入自动重生。
- 大气浮尘、出生点圆环、落地/重生扩散波纹。

### 角色
- 按 R15 结构搭建的程序化角色：Head、UpperTorso、LowerTorso、UpperArm、LowerArm、Hand、UpperLeg、LowerLeg、Foot。
- 全身纯白材质，蓝色反向外壳描边，**无五官**。
- 完全程序化动画状态：
  - `IDLE` 站立呼吸
  - `WALK` 行走（手臂/腿反向摆动、膝盖弯曲、躯干起伏）
  - `JUMP` 离地上升（展臂、收腿）
  - `FALL` 下落（身体舒展、轻微摆动）
  - 起跳伸展、落地挤压的弹簧效果
- 第三人称镜头：右键拖动环绕，滚轮缩放，WASD 相对镜头移动，角色平滑转向移动方向。

### 移动参数
为贴近 Roblox 默认手感，距离直接按 stud 建模（1 世界单位 = 1 stud）：

| 参数 | 数值 |
|---|---:|
| WalkSpeed | 16 studs/s |
| JumpPower | 50 |
| Gravity | 196.2 studs/s² |
| 角色碰撞胶囊 | 半径 0.9 / 高度 5.6 |
| 边缘支撑半径 | 0.68 |
| 内部物理步长 | 120 Hz |

另外实现了 Roblox 玩家会明显感知到的 Coyote Time（0.1 秒）与跳跃输入缓冲（0.13 秒），让边缘起跳更可靠。

---

## 运行方式

项目是纯静态站点，不需要安装依赖或打包。由于使用 ES Modules，**不能直接双击 `index.html`**，需要启动一个本地静态服务器：

```bash
cd GoWork
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

也可以用 Node：

```bash
npx serve .
```

### 部署到 GitHub Pages

1. 将整个目录内容推送到 GitHub 仓库。
2. 仓库 **Settings → Pages**。
3. **Build and deployment** 选择 **Deploy from a branch**。
4. 选择 `main` 分支和 `/ (root)`，保存。
5. 等待 GitHub Pages 发布即可。

无需 GitHub Actions、npm install 或构建步骤。仓库内的 Three.js 已本地化，运行时不需要访问 CDN。

---

## 操作

| 输入 | 功能 |
|---|---|
| `W` `A` `S` `D` / 方向键 | 相对镜头移动 |
| `Space` | 跳跃 |
| 按住鼠标右键拖动 | 环绕镜头 |
| 鼠标滚轮 | 镜头缩放（6–22 studs） |
| `R` | 返回出生点 |
| `F3` | 显示/隐藏运行诊断面板 |
| `H` | 显示/隐藏玩家胶囊碰撞体和平台碰撞盒 |

> 建议在桌面浏览器中游玩。移动端触屏操控尚未实现。

---

## 目录结构

```text
.
├─ index.html               # 页面骨架与 HUD
├─ styles.css               # UI、加载/坠落过场、响应式样式
├─ src/
│  ├─ main.js               # 启动、主循环、重生、调试可视化
│  ├─ config.js             # 移动、镜头与角色参数
│  ├─ input.js              # 键鼠输入与动作边沿触发
│  ├─ camera.js             # 第三人称镜头
│  ├─ player-controller.js  # 120 Hz 角色运动、碰撞与地面检测
│  ├─ character.js          # R15 角色建模、描边、接触阴影、程序化动画
│  ├─ world.js              # 平台、灯光、标记、粒子、碰撞盒
│  ├─ sky.js                # 着色器天空盒
│  ├─ effects.js            # 落地/重生波纹
│  └─ ui.js                 # HUD 状态更新
├─ vendor/                  # 本地化的 Three.js r187 及 MIT 许可证
├─ preview.png
└─ preview-overview.png
```

---

## 开发备注

- **移动**：水平方向使用加速度/减速度逼近目标速度；空中保留一定动量。物理以 120 Hz 固定子步运行，避免不同刷新率造成跳跃弧线差异。
- **碰撞**：角色采用胶囊近似（半径 0.9、高 5.6）。墙面碰撞半径大于边缘支撑半径，站立时边缘判定更接近“脚在平台上”，而不是整个胶囊浮在平台外。按 `H` 可查看实际碰撞体。
- **动画**：没有使用 GLB 骨骼或动画片段，全部由关节目标姿态 + 阻尼插值实时生成。所有关节层级与 R15 命名保持一致，后续可直接替换为正式模型。
- **天空盒**：由全屏级片元着色器实时生成云层和太阳，不使用外部图片资源；球体跟随相机，因此玩家跳下平台时背景仍然连续。
- **目前范围**：这是一个移动手感与场景验证草稿，尚未实现礼物收集、坍塌阶段、信标撤离、金礼物、回合选择、升级/诅咒、敌人或多人游戏。

### 关于多人游戏

GitHub Pages 只能托管静态前端。如果进入多人阶段，需要额外部署权威服务器（例如 Node.js + Colyseus / geckos.io / WebSocket 自建房间），并将当前客户端中的运动与回合状态迁移到服务器权威逻辑。现有 `PlayerController` / `World` / `Character` 分层可以保留，但网络同步层需要新增。

---

## 素材与授权

- 本项目是受 Nullscape 启发的技术原型，不包含原游戏的代码或素材；Nullscape 名称与相关概念的权利归原作者所有。
- [Three.js](https://threejs.org/) r187，MIT License；`RoundedBoxGeometry` 来自 Three.js examples，同样遵循 MIT。许可证见 [`vendor/THREE-LICENSE.txt`](./vendor/THREE-LICENSE.txt)。
- 其余模型、贴图、天空、图标与 UI 均在运行时或仓库内程序化生成，无外部美术资源。
