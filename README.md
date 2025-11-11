# PlantsVsZombies

这是一个使用 C++ 和 Qt (Qt Widgets, QGraphicsView) 实现的 Plants vs Zombies 风格的小游戏，作为作者的作业项目。

## 项目概览
- 语言：C++
- 框架：Qt6 (Widgets, Multimedia)
- 构建系统：CMake
- 入口：`main.cpp`（创建 QApplication 并展示 `MainScene`）

项目采用 QGraphicsScene / QGraphicsView 管理游戏元素（植物、僵尸、子弹、阳光等），并通过 QTimer 控制游戏节奏与动画。

## 目录结构（重点文件和模块说明）
根目录下主要文件/目录：

- `CMakeLists.txt`：CMake 配置，启用 AUTOUIC/AUTOMOC/AUTORCC，链接 Qt Widgets/Multimedia。
- `main.cpp`：程序入口。
- `mainscene.cpp` / `mainscene.h` / `mainscene.ui`：主窗口与游戏流程控制，负责场景搭建、定时器、生成阳光与僵尸、处理开始/暂停/结束等。
- `res.qrc`：Qt 资源文件，包含图片、音频等资源。
- `GameRes/`：资源目录（例如 `GameRes/images` 存放贴图）。

实体类（部分，按功能分组）：

- 植物系列（Plant）：
	- `plant.h` / `plant.cpp`：植物基类。
	- `peashooter.*`、`sunflower.*`、`wallnut.*`、`cherrybomb.*`、`potatomine.*`、`snowpea.*`、`snowpeashooter.*` 等：具体植物实现。

- 僵尸系列（Zombie）：
	- `zombie.*`：僵尸基类。
	- `nomalzombie.*`、`screenzombie.*`、`bucketzombie.*`、`conezombie.*`、`footballzombie.*`：不同类型僵尸。

- 交互 / UI / 管理：
	- `shop.*`：管理阳光、卡片购买与显示。
	- `card.*`、`cardscontainer.*`、`selectplant.*`：卡片选择与拖拽相关。
	- `startwidget.*`、`settingsmenu.*`：启动界面与设置对话框。

- 其它游戏对象：
	- `bullet.*`：子弹，处理碰撞与伤害。
	- `sunlight.*`：阳光实体，收集后增加商店阳光值。
	- `mower.*`：割草机，行末防护机制。
	- `shovel.*`：铲子，用于移除植物。
	- `myobj.*`：可能为自定义基类（如事件/公共方法）。

- 构建/自动生成文件夹：
	- `build/`：本地 CMake 构建输出（调试/生成的 moc/rcc 文件等）。
	- `Game_autogen/`：Qt 自动生成 (moc、uic) 的代码输出。

## 主要架构与运行流程（摘要）

- 启动：`main.cpp` 创建 `QApplication`，实例化并显示 `MainScene`。
- 场景管理：`MainScene` 使用 `QGraphicsScene` 和 `QGraphicsView`，所有游戏对象作为 `QGraphicsItem` 或其派生加入 `scene`。
- 定时器：两个主要定时器
	- `timer`（每秒）：用于周期性生成阳光、触发僵尸生成等
	- `moveTimer`（约 30ms）：用于动画与对象移动（推进僵尸、子弹、场景动画）
- 地图/配置：通过 `QSettings("config.ini")` 读取地图（行、列、是否有割草机等）和僵尸生成行信息。
- 信号/槽：大量使用 Qt 的信号槽机制连接对象间交互（如阳光被收集后通知 Shop、卡片点击触发 Shop 添加卡片、GamePause/GameOver/GameContinue 等）。

## 构建与运行（PowerShell 示例）
在 Windows (PowerShell) 上的一个常见构建流程（假定已安装 CMake、Ninja、并且系统能定位到 Qt6）：

```powershell
# 在项目根目录运行：
cmake -S . -B build -G "Ninja"
cmake --build build
# 运行可执行文件（根据构建输出路径）：
.\build\Game.exe
```

注意：
- 你需要在系统上安装 Qt6（并确保 CMake 能找到 Qt6，必要时设置 `CMAKE_PREFIX_PATH` 指向 Qt 安装目录）。
- CMakeLists 已启用 Qt 的自动生成特性（AUTOUIC/AUTOMOC/AUTORCC），一般不需要手工运行 moc/uic/rcc。

## 调试与开发建议
- 如果想做功能修改或新增植物/僵尸，优先查看并继承相应的基类 `Plant` 或 `Zombie`。
- 使用 `QGraphicsItem` 的坐标系统时注意 z-value（渲染层次）与 item 的位置关系。
- 在调试定时器相关问题时，建议把 `moveTimer` 的间隔临时调大以便观察行为。

## 可选拓展 / 下一步建议
- 为主要类（如 `Plant`、`Zombie`、`Shop`、`PlantArea`）添加更详细的 API 文档（方法/成员/信号槽）。
- 增加一个 CONTRIBUTING.md，说明如何在本地搭建 Qt 环境并运行项目。
- 为关键逻辑编写单元测试（例如植物伤害/僵尸受伤/阳光收集逻辑），尽管 Qt GUI 逻辑测试可能需要集成测试或模拟器。

---

