# 裂变活动数据看板 - 完整实现 Prompt

> 本文档提供完整的、可复用的 Prompt，用于生成一个功能完整的裂变营销活动数据分析看板。
>
> **适用场景**：病毒式营销活动、推荐裂变分析、社交网络传播分析
>
> **技术栈**：纯前端（HTML + CSS + JavaScript + Chart.js + vis-network），无需后端

---

## 📋 项目概述

生成一个单文件 HTML 数据看板，用于分析裂变营销活动的传播效果。用户上传 CSV 文件后，系统自动计算关键指标、生成多维度图表，并通过交互式网络图展示完整的裂变关系链条。

---

## 🎯 完整 Prompt

### Part 1: 角色定位与目标

```
# 角色和目标
你是一位精通数据可视化的前端开发专家，专注于创建交互式数据看板。

你的任务是生成一个单文件 HTML 应用程序（dashboard.html），用于分析病毒式营销（裂变）活动的数据。该应用需要支持用户上传 CSV 文件，并动态渲染：
- 6个关键业务指标（KPI卡片）
- 7个数据可视化图表
- 1个交互式裂变网络关系图

所有代码必须包含在一个 HTML 文件中，不依赖任何外部文件（除了CDN库）。
```

---

### Part 2: 技术要求

```
# 技术栈要求

## 必须使用的技术
1. **HTML5** - 页面结构
2. **CSS3** - 样式设计（使用 Flexbox/Grid 布局）
3. **原生 JavaScript (ES6+)** - 所有逻辑实现
4. **Chart.js 4.4.0** - 数据图表绘制（从 CDN 加载）
5. **Papa Parse 5.4.1** - CSV 文件解析（从 CDN 加载）
6. **vis-network 9.1.6** - 交互式网络图（从 CDN 加载）

## 禁止使用
- React、Vue、Angular 等框架
- jQuery 或其他工具库
- 外部 CSS 文件（所有样式写在 <style> 标签内）
- 任何需要编译/构建的工具

## CDN 引用示例
```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vis-network@9.1.6/dist/vis-network.min.js"></script>
<link href="https://cdn.jsdelivr.net/npm/vis-network@9.1.6/dist/dist/vis-network.min.css" rel="stylesheet">
```
```

---

### Part 3: 数据结构定义

```
# CSV 数据结构

用户将上传一个包含以下列（中文列名）的 CSV 文件：

| 列名 | 英文对照 | 说明 | 示例 |
|------|---------|------|------|
| 推广者 | promoter | 发起邀请的用户ID | 1380869016 |
| 被邀请者 | invited_user | 接受邀请的用户ID | 1383134214 |
| 邀请类型 | invitation_type | 邀请方式（如"注册关联"、"登录关联"） | 注册关联 |
| 关联日期 | association_date | 邀请发生的日期 | 2025/9/1 |

## CSV 示例数据
```
推广者,被邀请者,邀请类型,关联日期
1380869016,1383134214,注册关联,2025/9/1
1382412217,1383134219,注册关联,2025/9/1
1383056321,1383134239,注册关联,2025/9/1
```

## 数据量级
- 预计 2,000 - 5,000 条邀请记录
- 1,000 - 2,000 个独立用户
- 裂变深度 3-5 层
```

---

### Part 4: 功能需求 - KPI 指标

```
# KPI 指标卡片（6个）

显示在顶部，采用卡片式布局，每个卡片包含标题和数值。

## 1. 总推广人数
- **计算逻辑**: `COUNT(DISTINCT 推广者)`
- **显示格式**: "1,234 人"
- **说明**: 所有发起过邀请的独立用户数

## 2. 总拉新人数
- **计算逻辑**: `COUNT(DISTINCT 被邀请者)`
- **显示格式**: "5,678 人"
- **说明**: 所有被邀请的独立用户数

## 3. 核心裂变系数（K-Factor）
- **计算逻辑**: `总拉新人数 / 总推广人数`
- **显示格式**: "4.60"（保留2位小数）
- **说明**: 平均每个推广者带来的新用户数

## 4. 最大裂变层级
- **计算逻辑**: 使用 BFS 算法计算裂变网络的最大深度
- **显示格式**: "5 层"
- **说明**: 从种子用户到末端用户的最长路径长度

## 5. 被邀请者转化率
- **计算逻辑**: `(既是被邀请者又是推广者的用户数 / 总被邀请者数) × 100`
- **显示格式**: "10.30 %"（保留2位小数）
- **说明**: 被邀请后又成为推广者的用户占比

## 6. 裂变放大倍数
- **计算逻辑**: `总拉新人数 / 种子用户数`（种子用户 = 从未被邀请但邀请过他人的用户）
- **显示格式**: "9.70 x"（保留2位小数）
- **说明**: 种子用户的裂变放大效应
```

---

### Part 5: 功能需求 - 图表（7个）

```
# 数据可视化图表

## 图表布局
- **第一行**: 2个图表（50% + 50%）
- **第二行**: 2个图表（50% + 50%）
- **第三行**: 3个图表（33% + 33% + 33%）

---

## 第一行图表

### 1. 每日拉新趋势（折线图）
- **图表类型**: Line Chart
- **X轴**: 关联日期（按时间排序）
- **Y轴**: 每日新增的独立被邀请者数量
- **数据处理**:
  ```javascript
  // 按日期分组，统计每天的独立被邀请者
  const dailyData = {};
  data.forEach(row => {
      const date = row['关联日期'];
      if (!dailyData[date]) dailyData[date] = new Set();
      dailyData[date].add(row['被邀请者']);
  });
  ```
- **样式**: 蓝色曲线，填充渐变背景

### 2. Top 10 超级传播者（横向柱状图）
- **图表类型**: Horizontal Bar Chart
- **Y轴**: 推广者ID（显示前10名）
- **X轴**: 该推广者邀请的独立用户数量
- **排序**: 按邀请数量降序
- **数据处理**:
  ```javascript
  // 统计每个推广者的独立被邀请者数
  const promoterStats = {};
  data.forEach(row => {
      const promoter = row['推广者'];
      if (!promoterStats[promoter]) promoterStats[promoter] = new Set();
      promoterStats[promoter].add(row['被邀请者']);
  });
  // 排序并取 Top 10
  ```

---

## 第二行图表

### 3. 推广者邀请效率分层（环形图）
- **图表类型**: Doughnut Chart
- **分层标准**:
  - "邀请 1 人": 只邀请了1个人的推广者数量
  - "邀请 2-5 人": 邀请了2-5个人的推广者数量
  - "邀请 6-10 人": 邀请了6-10个人的推广者数量
  - "邀请 >10 人": 邀请超过10个人的推广者数量
- **显示**: 各层级的推广者数量和占比

### 4. 不同邀请类型贡献度（饼图）
- **图表类型**: Pie Chart
- **数据**: 按"邀请类型"分组，统计每种类型带来的独立被邀请者数量
- **说明**: 展示"注册关联"、"登录关联"等不同渠道的拉新贡献

---

## 第三行图表（裂变层级分析）

### 5. 裂变层级漏斗图（柱状图）
- **图表类型**: Bar Chart
- **X轴**: 层级（第0层、第1层、第2层...）
- **Y轴**: 该层级的用户数量
- **颜色**: 不同层级使用渐变色（深蓝→浅蓝→绿→橙→红）
- **Tooltip**: 显示数量和占比（如 "158人 (9.4%)"）
- **层级定义**:
  - 第0层: 种子用户（从未被邀请，但邀请过他人）
  - 第1层: 被第0层邀请的用户
  - 第2层: 被第1层邀请的用户
  - 以此类推...

### 6. 各层级平均邀请人数（雷达图）
- **图表类型**: Radar Chart
- **维度**: 第0层、第2层、第3层、第4层（排除第1层，因为他们邀请数为0）
- **数值**: 每层用户的平均邀请人数
- **计算示例**:
  ```javascript
  // 第0层平均邀请数 = 第0层所有用户的邀请总数 / 第0层用户数
  avgInvitations = totalInvitations / userCount
  ```

### 7. 裂变转化率趋势（柱状图）
- **图表类型**: Bar Chart
- **X轴**: 转化路径（如 "第0层→第1层", "第1层→第2层"）
- **Y轴**: 转化率（%）
- **计算逻辑**:
  ```javascript
  // 第N层到第N+1层的转化率
  conversionRate = (第N+1层用户数 / 第N层用户数) × 100
  ```
- **Y轴格式**: 显示百分号（如 "90.5%"）
```

---

### Part 6: 核心功能 - 裂变网络关系图

```
# 交互式裂变网络图

## 技术实现
使用 **vis-network** 库创建分层网络图。

## 布局要求
- **位置**: 所有图表下方，独立的全宽容器
- **尺寸**: 宽度100%，高度 700px（移动端 500px）
- **标题**: "🌐 裂变网络关系图"

---

## 节点设计

### 节点属性
```javascript
{
    id: '1380869016',           // 用户ID
    label: '869016',            // 显示后6位（避免过长）
    level: 0,                   // 所属层级
    color: {
        background: '#667eea',  // 根据层级着色
        border: '#333333'
    },
    size: 25,                   // 根据邀请人数动态调整 (10-50)
    title: '用户: 1380869016<br>层级: 第0层<br>邀请人数: 44'  // 悬停提示
}
```

### 分层着色方案
| 层级 | 颜色 | 说明 |
|------|------|------|
| 第0层 | `#667eea` 深蓝色 | 种子用户 |
| 第1层 | `#64b5f6` 浅蓝色 | 一级被邀请者 |
| 第2层 | `#81c784` 绿色 | 二级推广者 |
| 第3层 | `#ffb74d` 橙色 | 三级推广者 |
| 第4层 | `#e57373` 红色 | 深度裂变用户 |

### 节点大小计算
```javascript
// 根据邀请人数动态调整，最小10，最大50
const nodeSize = Math.min(10 + invitedCount * 2, 50);
```

---

## 边（连接线）设计
```javascript
{
    from: '1380869016',  // 推广者
    to: '1383134214',    // 被邀请者
    arrows: 'to',        // 箭头指向被邀请者
    color: { color: '#999999', opacity: 0.5 },
    smooth: { type: 'cubicBezier' }  // 曲线连接
}
```

---

## 布局配置
```javascript
layout: {
    hierarchical: {
        enabled: true,
        direction: 'UD',          // 从上到下（Up-Down）
        sortMethod: 'directed',   // 按层级排序
        levelSeparation: 150,     // 层级间距
        nodeSpacing: 100          // 同层节点间距
    }
},
physics: {
    enabled: false  // 禁用物理引擎（使用固定布局）
}
```

---

## 交互功能

### 1. 筛选控制按钮（4个）
在网络图上方提供筛选按钮：

| 按钮 | 功能 | 实现逻辑 |
|------|------|---------|
| **只显示前3层** | 默认模式，减少视觉拥挤 | 过滤 `level <= 2` 的节点 |
| **显示完整网络** | 展示所有节点和边 | 显示所有数据 |
| **只显示超级推广者** | 只显示邀请人数>10的用户 | 过滤 `invitedCount > 10` |
| **重置视图** | 恢复到默认状态（前3层） | 重新加载默认筛选 |

### 2. 典型案例高亮按钮（3个）
在网络图下方提供案例按钮：

#### 案例1: 最深裂变路径
- **逻辑**: 找到最大层级的用户，向上追溯到种子用户
- **实现**:
  ```javascript
  // 从最深层用户开始
  let current = maxLayerUsers[0];
  const path = [current];

  // 沿着 inviterMap 向上追溯
  while (inviterMap[current]) {
      current = inviterMap[current];
      path.unshift(current);  // 插入到开头
  }
  ```
- **高亮效果**: 路径上的节点变为红色 `#ff6384`，边框加粗

#### 案例2: 超级KOL裂变
- **逻辑**: 找到邀请人数最多的种子用户，展示其直接被邀请者（前10个）
- **高亮效果**: KOL节点和其直接下级节点高亮

#### 案例3: 高转化链条
- **逻辑**: 找到连续多层都有转化的路径（被邀请者又成为推广者的链条）
- **实现**: 从第0层开始，逐层检查是否有用户继续邀请他人

### 3. 鼠标交互
- ✅ **悬停**: 显示用户详细信息（ID、层级、邀请人数）
- ✅ **缩放**: 鼠标滚轮缩放画布
- ✅ **拖拽**: 拖动画布移动视图
- ✅ **导航按钮**: vis-network 自带的导航控制器

### 4. 自动聚焦
点击典型案例按钮后，自动缩放并居中显示高亮路径：
```javascript
networkInstance.fit({
    nodes: pathNodes,
    animation: {
        duration: 1000,
        easingFunction: 'easeInOutQuad'
    }
});
```
```

---

### Part 7: 核心算法 - 层级计算

```
# 裂变层级穿透算法

## 核心数据结构
```javascript
const hierarchyData = {
    userLayer: {},      // 用户ID → 层级编号
    layerUsers: {},     // 层级编号 → 用户ID数组
    layerStats: {},     // 层级编号 → 统计数据
    maxLayer: 4,        // 最大层级
    seedUsers: Set,     // 种子用户集合
    inviterMap: {},     // 被邀请者 → 推广者（向上追溯）
    invitedMap: {}      // 推广者 → 被邀请者集合（向下追溯）
};
```

## BFS 层级计算算法
```javascript
function buildViralHierarchy(data) {
    const inviterMap = {};
    const invitedMap = {};
    const allUsers = new Set();

    // 1. 构建关系图
    data.forEach(row => {
        const promoter = row['推广者'];
        const invited = row['被邀请者'];

        allUsers.add(promoter);
        allUsers.add(invited);

        // 向下追溯: promoter → invited
        if (!invitedMap[promoter]) {
            invitedMap[promoter] = new Set();
        }
        invitedMap[promoter].add(invited);

        // 向上追溯: invited → promoter
        inviterMap[invited] = promoter;
    });

    // 2. 找到种子用户（第0层）
    const userLayer = {};
    const seedUsers = new Set();

    allUsers.forEach(user => {
        // 条件: 从未被邀请 && 邀请过他人
        if (!inviterMap[user] && invitedMap[user]) {
            seedUsers.add(user);
            userLayer[user] = 0;
        }
    });

    // 3. BFS 向下分层
    const queue = Array.from(seedUsers);

    while (queue.length > 0) {
        const current = queue.shift();
        const currentLayer = userLayer[current];

        if (invitedMap[current]) {
            invitedMap[current].forEach(invited => {
                // 避免重复赋值（防止循环引用）
                if (userLayer[invited] === undefined) {
                    userLayer[invited] = currentLayer + 1;
                    queue.push(invited);
                }
            });
        }
    }

    // 4. 分组统计
    const layerUsers = {};
    let maxLayer = 0;

    Object.keys(userLayer).forEach(user => {
        const layer = userLayer[user];
        if (!layerUsers[layer]) {
            layerUsers[layer] = [];
        }
        layerUsers[layer].push(user);
        maxLayer = Math.max(maxLayer, layer);
    });

    // 5. 计算每层统计数据
    const layerStats = {};
    for (let layer = 0; layer <= maxLayer; layer++) {
        const users = layerUsers[layer] || [];
        const invitationCounts = users.map(user =>
            invitedMap[user] ? invitedMap[user].size : 0
        );

        layerStats[layer] = {
            userCount: users.length,
            avgInvitations: invitationCounts.length > 0
                ? invitationCounts.reduce((a, b) => a + b, 0) / invitationCounts.length
                : 0,
            totalInvitations: invitationCounts.reduce((a, b) => a + b, 0)
        };
    }

    return {
        userLayer,
        layerUsers,
        layerStats,
        maxLayer,
        seedUsers,
        inviterMap,
        invitedMap
    };
}
```

## 算法复杂度
- **时间复杂度**: O(V + E)
  - V = 用户数量
  - E = 邀请关系数量
- **空间复杂度**: O(V)
```

---

### Part 8: UI/UX 设计要求

```
# 界面设计规范

## 配色方案
- **主色调**: 紫色渐变 `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- **背景色**: 使用主色调渐变
- **卡片背景**: 白色 `#ffffff`
- **文字颜色**:
  - 主标题: `#667eea`
  - 副标题: `#666666`
  - 数值: `#667eea`（加粗）

## 布局规范
- **容器最大宽度**: 1600px（居中显示）
- **卡片圆角**: 15px
- **卡片阴影**: `0 5px 15px rgba(0, 0, 0, 0.1)`
- **卡片间距**: 20-25px
- **悬停效果**:
  - 上移: `translateY(-5px)`
  - 阴影加深: `0 10px 25px rgba(0, 0, 0, 0.15)`

## 响应式设计
```css
@media (max-width: 1200px) {
    .charts-section-row3 {
        grid-template-columns: 1fr;  /* 第三行改为单列 */
    }
}

@media (max-width: 768px) {
    .charts-section {
        grid-template-columns: 1fr;  /* 所有图表改为单列 */
    }
    .kpi-section {
        grid-template-columns: 1fr;  /* KPI卡片单列 */
    }
    #viralNetwork {
        height: 500px;  /* 网络图高度减小 */
    }
}
```

## 动画效果
- 卡片悬停: `transition: transform 0.3s, box-shadow 0.3s;`
- 按钮点击: `transform: translateY(-2px);`
- 网络图聚焦: 1秒缓动动画

## 加载状态
显示加载提示: "⏳ 正在处理数据..."

## 文件上传区域
```html
<label class="file-upload-label">
    📁 选择 CSV 文件
    <input type="file" id="csvFile" accept=".csv">
</label>
<span id="fileName">已选择: 裂变活动demo数据.csv</span>
```
```

---

### Part 9: 代码组织结构

```
# JavaScript 代码结构

## 全局变量
```javascript
let charts = {};              // 存储 Chart.js 实例（便于销毁）
let networkInstance = null;   // vis-network 实例
let hierarchyData = null;     // 层级数据
let fullNetworkData = null;   // 完整网络数据
let rawData = null;           // 原始CSV数据
```

## 核心函数清单

### 数据处理层
1. `processData(data)` - 主流程控制
2. `buildViralHierarchy(data)` - 构建层级关系
3. `calculateKPIs(data, hierarchy)` - 计算KPI指标

### 渲染层
4. `updateKPIs(kpis)` - 更新KPI显示
5. `generateDailyTrendChart(data)` - 生成每日趋势图
6. `generateTopPromotersChart(data)` - 生成Top10推广者图
7. `generateEfficiencyTiersChart(data)` - 生成效率分层图
8. `generateInvitationTypeChart(data)` - 生成邀请类型图
9. `generateHierarchyFunnelChart(hierarchy)` - 生成层级漏斗图
10. `generateLayerInvitationChart(hierarchy)` - 生成层级邀请对比图
11. `generateConversionTrendChart(hierarchy)` - 生成转化率趋势图
12. `generateViralNetworkGraph(data, hierarchy)` - 生成网络图

### 交互控制层
13. `createNetwork(data, maxLayer)` - 创建网络图实例
14. `filterNetwork(type)` - 筛选网络（前3层/完整/超级推广者）
15. `resetNetwork()` - 重置网络视图
16. `highlightCase(caseType)` - 高亮典型案例

### 工具函数
17. `findDeepestPath(hierarchy)` - 查找最深路径
18. `findSuperKOLPath(hierarchy)` - 查找超级KOL网络
19. `findHighConversionPath(hierarchy)` - 查找高转化链条

## 执行流程
```
用户上传CSV → Papa.parse解析 → processData()
    ↓
buildViralHierarchy() 构建层级
    ↓
calculateKPIs() 计算指标
    ↓
并行执行:
  - updateKPIs() 更新KPI
  - generate*Chart() 生成7个图表
  - generateViralNetworkGraph() 生成网络图
    ↓
用户交互:
  - filterNetwork() 筛选网络
  - highlightCase() 高亮案例
```
```

---

### Part 10: 测试与验证

```
# 功能测试清单

## 基础功能
- [ ] 上传CSV文件后能正确解析
- [ ] 6个KPI指标计算准确
- [ ] 7个图表正确渲染
- [ ] 网络图正确显示节点和边

## KPI验证
- [ ] 总推广人数 = CSV中推广者列的去重数量
- [ ] 总拉新人数 = CSV中被邀请者列的去重数量
- [ ] K-Factor = 拉新人数 / 推广人数
- [ ] 最大层级 ≥ 0（至少有种子用户层）
- [ ] 转化率在 0-100% 之间
- [ ] 放大倍数 > 0

## 图表验证
- [ ] 每日趋势图：日期按时间排序，数值为当天独立被邀请者数
- [ ] Top10推广者：显示邀请人数最多的前10名
- [ ] 效率分层：4个层级的推广者总数 = 总推广人数
- [ ] 邀请类型：各类型被邀请者总数 = 总拉新人数
- [ ] 层级漏斗：各层用户数总和 = 所有独立用户数
- [ ] 层级邀请对比：排除了第1层（因其邀请数为0）
- [ ] 转化率趋势：显示 N-1 个柱状（N为最大层级+1）

## 网络图验证
- [ ] 节点数量 = 参与裂变的独立用户数
- [ ] 边数量 = CSV记录数（去重后）
- [ ] 不同层级节点颜色不同
- [ ] 节点大小与邀请人数成正比
- [ ] 悬停显示正确的用户信息

## 交互功能
- [ ] "只显示前3层"按钮：只显示第0-2层节点
- [ ] "显示完整网络"按钮：显示所有节点
- [ ] "只显示超级推广者"按钮：只显示邀请>10人的用户
- [ ] "重置视图"按钮：恢复到前3层视图
- [ ] "最深裂变路径"按钮：高亮从种子到最深层的路径
- [ ] "超级KOL裂变"按钮：高亮邀请人数最多的用户及其网络
- [ ] "高转化链条"按钮：高亮连续多层转化的路径

## 响应式
- [ ] 在1920px宽屏显示正常
- [ ] 在1366px笔记本显示正常
- [ ] 在768px平板显示正常（单列布局）
- [ ] 在375px手机显示正常

## 性能
- [ ] 处理2000+条数据不卡顿
- [ ] 图表渲染时间 < 2秒
- [ ] 网络图缩放流畅（60fps）
```

---

## 📦 完整提示词（整合版）

```
你是一位精通数据可视化的前端开发专家。请生成一个单文件 HTML 应用（dashboard.html），用于分析病毒式营销裂变活动。

# 技术栈
- HTML5 + CSS3 + 原生 JavaScript (ES6+)
- Chart.js 4.4.0（图表）
- Papa Parse 5.4.1（CSV解析）
- vis-network 9.1.6（网络图）
- 所有库从 CDN 加载，样式写在 <style> 标签内

# CSV 数据结构（中文列名）
- 推广者: 发起邀请的用户ID
- 被邀请者: 接受邀请的用户ID
- 邀请类型: 如"注册关联"、"登录关联"
- 关联日期: 格式 2025/9/1

# 功能需求

## 1. KPI卡片（6个）
1. 总推广人数: COUNT(DISTINCT 推广者)
2. 总拉新人数: COUNT(DISTINCT 被邀请者)
3. 核心裂变系数: 拉新人数 / 推广人数（2位小数）
4. 最大裂变层级: BFS算法计算网络深度
5. 被邀请者转化率: (既是被邀请者又是推广者的用户数 / 总被邀请者数) × 100%
6. 裂变放大倍数: 总拉新人数 / 种子用户数

## 2. 数据图表（7个）

### 第一行（2个）
1. 每日拉新趋势（折线图）: X轴=日期，Y轴=每日独立被邀请者数
2. Top 10 超级传播者（横向柱状图）: 显示邀请人数最多的前10名推广者

### 第二行（2个）
3. 推广者邀请效率分层（环形图）: 按"邀请1人/2-5人/6-10人/>10人"分层
4. 不同邀请类型贡献度（饼图）: 各邀请类型带来的被邀请者数量占比

### 第三行（3个，新增裂变层级分析）
5. 裂变层级漏斗图（柱状图）: 展示各层级（第0层、第1层...）的用户数量和占比
6. 各层级平均邀请人数（雷达图）: 对比第0/2/3/4层的平均邀请数（排除第1层）
7. 裂变转化率趋势（柱状图）: 展示"第0层→第1层"、"第1层→第2层"等转化率

## 3. 交互式裂变网络图（使用 vis-network）

### 节点设计
- ID: 用户ID，label显示后6位
- 颜色: 按层级着色（第0层深蓝 #667eea → 第4层红色 #e57373）
- 大小: 根据邀请人数动态调整（10-50px）
- Tooltip: 显示"用户ID、层级、邀请人数"

### 边设计
- from: 推广者，to: 被邀请者
- 箭头指向被邀请者
- 灰色半透明曲线

### 布局
- 层次化布局，从上到下（direction: 'UD'）
- 层级间距150px，同层节点间距100px
- 禁用物理引擎（使用固定布局）

### 交互功能
#### 筛选按钮（4个，在网络图上方）
1. "只显示前3层"（默认）: 过滤 level <= 2
2. "显示完整网络": 显示所有节点
3. "只显示超级推广者": 过滤邀请人数 > 10
4. "重置视图": 恢复默认

#### 典型案例按钮（3个，在网络图下方）
1. "案例1：最深裂变路径": 从最深层向上追溯到种子用户，高亮整条路径
2. "案例2：超级KOL裂变": 高亮邀请人数最多的用户及其直接被邀请者（前10个）
3. "案例3：高转化链条": 高亮连续多层都有转化的路径

点击案例后：节点变红色(#ff6384)，边框加粗，自动聚焦到路径（1秒动画）

## 4. 核心算法：层级计算（BFS）

```javascript
function buildViralHierarchy(data) {
    // 1. 构建双向图
    const inviterMap = {};  // 被邀请者 → 推广者（向上追溯）
    const invitedMap = {};  // 推广者 → Set(被邀请者)（向下追溯）

    data.forEach(row => {
        const promoter = row['推广者'];
        const invited = row['被邀请者'];
        if (!invitedMap[promoter]) invitedMap[promoter] = new Set();
        invitedMap[promoter].add(invited);
        inviterMap[invited] = promoter;
    });

    // 2. 找种子用户（第0层）: 从未被邀请 && 邀请过他人
    const userLayer = {};
    const seedUsers = new Set();
    allUsers.forEach(user => {
        if (!inviterMap[user] && invitedMap[user]) {
            seedUsers.add(user);
            userLayer[user] = 0;
        }
    });

    // 3. BFS向下分层
    const queue = Array.from(seedUsers);
    while (queue.length > 0) {
        const current = queue.shift();
        const currentLayer = userLayer[current];
        if (invitedMap[current]) {
            invitedMap[current].forEach(invited => {
                if (userLayer[invited] === undefined) {
                    userLayer[invited] = currentLayer + 1;
                    queue.push(invited);
                }
            });
        }
    }

    // 4. 分组统计（返回 userLayer, layerUsers, layerStats, maxLayer, seedUsers, inviterMap, invitedMap）
}
```

## 5. UI设计规范
- 背景: 紫色渐变 linear-gradient(135deg, #667eea 0%, #764ba2 100%)
- 卡片: 白色，圆角15px，阴影 0 5px 15px rgba(0,0,0,0.1)
- 悬停: 上移5px，阴影加深
- 响应式:
  - < 1200px: 第三行图表改为单列
  - < 768px: 所有图表和KPI改为单列
- 网络图尺寸: 宽度100%，高度700px（移动端500px）

## 6. 代码组织
- 文件上传 → Papa.parse → processData()
- processData() 调用:
  1. buildViralHierarchy() 构建层级
  2. calculateKPIs() 计算指标
  3. updateKPIs() 更新显示
  4. generate*Chart() × 7 生成图表
  5. generateViralNetworkGraph() 生成网络图
- 交互函数: filterNetwork(), resetNetwork(), highlightCase()

请生成完整的、可直接运行的 dashboard.html 文件。
```

---

## ✅ 使用说明

### 如何使用此 Prompt

1. **复制整合版 Prompt**（最后一节）到 AI 对话框
2. **可选**：根据实际需求调整：
   - CSV列名（如果是英文列名，需修改）
   - KPI计算公式
   - 图表类型和样式
   - 网络图颜色方案
3. **运行**：AI将生成完整的 `dashboard.html` 文件
4. **测试**：
   - 准备符合格式的 CSV 文件
   - 用浏览器打开 HTML 文件
   - 上传 CSV，查看效果

### 数据准备要求

CSV 文件必须包含以下列（顺序可变）：
```
推广者,被邀请者,邀请类型,关联日期
1380869016,1383134214,注册关联,2025/9/1
1382412217,1383134219,注册关联,2025/9/1
...
```

### 常见问题

**Q: 如果CSV列名是英文怎么办？**
A: 修改 Prompt 中的列名映射，例如：
```javascript
const promoter = row['promoter'];  // 替换 row['推广者']
const invited = row['invited_user'];  // 替换 row['被邀请者']
```

**Q: 如果数据量超过10000条怎么办？**
A: 建议在 Prompt 中增加性能优化要求：
- 网络图默认只显示前2层
- 使用虚拟滚动优化节点渲染
- 添加数据采样选项

**Q: 可以增加其他图表吗？**
A: 可以！在 Part 5 中添加新的图表需求即可，例如：
- 时段分布热力图
- 地域分布地图（如果有地理数据）
- 推广者活跃度时间线

---

## 📄 许可与贡献

本 Prompt 模板为开源资源，欢迎根据实际需求修改和分享。

**版本**: v1.0
**最后更新**: 2025-10-22
**适用 AI**: Claude, GPT-4, 其他支持长文本的 LLM

---

**提示**：此 Prompt 已经过实际项目验证，可直接用于生成功能完整的裂变数据看板。如需定制化功能，请在对应的 Part 中添加详细说明。
