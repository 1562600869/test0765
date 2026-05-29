## 1. 架构设计

```mermaid
flowchart TB
    UI["UI层 (HTML/CSS)"] --> Canvas["Canvas渲染层"]
    Canvas --> State["状态管理层"]
    State --> VP["消失点管理"]
    State --> GL["透视线计算"]
    State --> AL["辅助线管理"]
    State --> Draw["绘制管理"]
    State --> Export["导出管理"]
```

## 2. 技术说明

- **前端**：纯原生HTML5 + CSS3 + JavaScript（ES6+），零依赖
- **构建工具**：无，单文件 index.html 直接打开即用
- **后端**：无
- **画布技术**：HTML5 Canvas 2D API

### 技术约束

- 单文件架构：所有HTML、CSS、JS写在一个index.html中
- 不使用任何第三方库或框架
- 不需要Node.js或任何构建步骤
- 浏览器直接打开即可使用

## 3. 模块设计

### 3.1 渲染管线

采用分层Canvas渲染策略（逻辑分层，实际可使用单个Canvas + 重绘）：

| 层级 | 内容 | 渲染方式 |
|------|------|----------|
| 底层 | 背景网格 | 静态绘制，窗口resize时重绘 |
| 中层 | 透视线 + 辅助线 | 消失点移动或辅助线变化时重绘 |
| 顶层 | 用户绘制内容 | 实时绘制，存储路径数据 |

### 3.2 核心数据结构

```
状态对象:
- mode: 'one-point' | 'two-point'       // 透视模式
- tool: 'select' | 'guide' | 'draw'      // 当前工具
- vanishingPoints: [{x, y}]              // 消失点坐标数组
- guideLines: [{x1,y1,x2,y2,selected}]   // 辅助线数组
- drawPaths: [[{x,y}]]                   // 绘制路径数组
- perspectiveLineCount: number            // 每个消失点辐射线数量
```

### 3.3 交互状态机

```mermaid
stateDiagram-v2
    [*] --> 选择模式
    选择模式 --> 拖拽消失点: 点击消失点
    选择模式 --> 选中辅助线: 点击辅助线
    选择模式 --> 空闲: 无操作
    拖拽消失点 --> 选择模式: 释放鼠标
    选中辅助线 --> 删除辅助线: 按Delete键
    删除辅助线 --> 选择模式: 删除完成
    辅助线模式 --> 绘制辅助线: 鼠标按下拖拽
    绘制辅助线 --> 辅助线模式: 释放鼠标
    绘制模式 --> 徒手绘制: 鼠标按下移动
    徒手绘制 --> 绘制模式: 释放鼠标
```

## 4. 核心算法

### 4.1 透视线辐射计算

从消失点向四周等角度辐射射线，射线延伸至画布边界：

```
对于每个消失点 VP(x, y):
  for i = 0 to lineCount:
    angle = (2π / lineCount) * i
    endX = VP.x + cos(angle) * maxDistance
    endY = VP.y + sin(angle) * maxDistance
    绘制线段 (VP.x, VP.y) → (endX, endY)
```

### 4.2 辅助线命中检测

计算鼠标点击位置到线段的距离，阈值5px内视为选中：

```
点到线段距离 = 使用向量投影计算
if (距离 < 5px) → 选中该辅助线
```

## 5. 导出功能

使用 Canvas.toDataURL('image/png') 将画布内容转为PNG数据，创建临时 `<a>` 标签触发下载。
