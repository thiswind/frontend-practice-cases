# 软件开发综合实践 · 教师案例仓库（2026年秋季学期）

本仓库是《软件开发综合实践》八次课堂案例的教师演示代码，内容与学生实践指南一至八的"课堂案例复现"部分一一对应，保存每个案例完成后的**最终状态**，供课堂演示、投屏对照和学生自查使用。

## 目录

| 目录 | 案例 | 对应指南 | 核心技术 |
|---|---|---|---|
| 01-homepage | 个人主页v1 | 学生实践指南一 | HTML基础、Git三步提交 |
| 02-feedback-form | 课程反馈信息采集页 | 学生实践指南二 | 语义化HTML、表单、CSS基础 |
| 03-courses-page | 响应式课程展示页（纯CSS版+Bootstrap版） | 学生实践指南三 | Flex、Grid、媒体查询、Bootstrap |
| 04-score-stat | 班级成绩统计工具 | 学生实践指南四 | JavaScript语法、数组高阶方法 |
| 05-todo-app | 交互式任务清单 | 学生实践指南五 | DOM、事件、localStorage |
| 06-dashboard | 双库数据看板 | 学生实践指南六 | jQuery、fetch、ECharts、Chart.js |
| 07-three-d | 旋转展示台 + 校园角标 | 学生实践指南七 | Three.js、A-Frame |
| 08-integration | 迷你版校园信息中心 | 学生实践指南八 | 技术整合、质量检查 |
| data | 课程统一数据集 | — | books / studyrooms / empty |
| 各项目内 libs | 前端库本地副本 | — | 保证课堂无外网也能运行 |

## 怎么运行

**方式一（推荐）：本地服务器**

```bash
cd 08-integration
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

**方式二：VS Code Live Server 插件**，右键 index.html → Open with Live Server。

**file:// 警告**：Chrome 直接双击打开含 fetch 的页面（06-dashboard、08-integration）会被 CORS 策略拦截，本地 JSON 加载失败——这正是课堂上讲解"为什么需要本地服务器"的现成素材。01至05、07 不含 fetch，可直接双击打开。

## 课程统一数据集

| 文件 | 内容 | 使用环节 |
|---|---|---|
| data/books.json | 图书馆月度借阅（12个月×6品类） | 学生实践指南六案例、课堂作业六、期末大作业 |
| data/studyrooms.json | 校园自习室信息（12间） | 课堂作业六研究任务、学生实践指南八、期末大作业 |
| data/empty.json | 空数据结构 | 四状态测试（暂无数据） |

数据为**教学演示用途的虚构数据，非真实统计**。学生使用时须按课程要求在页面标注"数据来源：课程统一数据集"。课堂作业六的看板案例读取 `data/books.json`（学生实践指南六写法为项目内 `data/books.json`，案例已内置同款数据）。

## 本地依赖库（libs）

各项目 `libs/` 内置当堂所需库的本地副本，版本固定，保证课堂在无外网或 CDN 不稳定时仍可运行：

jquery 3.7.1 · Bootstrap 5.3.3 · ECharts 5.5.1 · Chart.js 4.4.4 · three.js r128（含 OrbitControls） · A-Frame 1.5.0

## 与学生仓库的关系

学生按指南在**个人 frontend-practice 仓库**内逐课新建文件夹（homepage、feedback-form……）亲手复现，形成自己的提交历史；本仓库是教师演示终态，供对照检查。进度报告"与教师案例的差异"一栏即以此为参照。

---
仅用于云南大学《软件开发综合实践》课程教学。课程负责人：胡矿。
