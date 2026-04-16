# 🍜 大学城美食地图

> 专为高校学生设计的本地化美食发现工具，AI 推荐 × 实时筛选 × 地图可视化，一站式解决「今天吃什么」的决策困境。

**[🔗 在线体验 →](https://lisixuanfoodmap.netlify.app)**

---

## ✨ 功能亮点

- **✦ AI 美食助理** — 自然语言对话推荐，支持「预算15元吃辣」「早八前快速早餐」「三人聚餐有氛围」等真实场景
- **🗺 可视化地图** — SVG 手绘地图，3 所高校 + 周边餐厅 Pin 点全览，支持缩放，筛选结果实时联动
- **⚡ 多维筛选** — 品类 × 价格区间 × 营业状态 × 关键词，4 维组合过滤，列表与地图同步刷新
- **📋 餐厅榜单** — 综合评分 / 最多点评 / 价格最低三种排序，点击直跳地图定位
- **📸 打卡记录** — 热门打卡排行，个人收藏与打卡历史
- **🎁 学生优惠** — 聚合周边商家优惠活动，开业特惠、饮品折扣、学生证专属

---

## 🛠 技术栈

| 项目 | 方案 |
|------|------|
| 框架 | 原生 HTML / CSS / JavaScript，**零依赖** |
| 地图 | 手写 SVG + 动态 viewBox 缩放 |
| 布局 | CSS Flexbox，100vh shell 固定高度自适应 |
| 动效 | 纯 CSS `@keyframes`，无动画库 |
| 字体 | Plus Jakarta Sans + Noto Sans SC |
| 部署 | 单文件，Netlify Drop 直接拖拽上线 |

---

## 🚀 快速开始

无需安装，无需构建，直接打开：

```bash
# 克隆仓库
git clone https://github.com/你的用户名/university-food-map.git

# 直接用浏览器打开
open index.html
```

或者将 `index.html` 拖拽至 [Netlify Drop](https://app.netlify.com/drop) 即可一键部署。

---

## 📁 项目结构

```
university-food-map/
└── index.html    # 全部代码，单文件交付
```

---

## 🔄 版本迭代

**V1** — 产品原型，建立地图 + 列表双栏结构与 AI 推荐入口

**V2** — UI 系统化重构，引入设计 Token，强化视觉层级与动效

**V3（当前）** — 生产环境修复：
- 移除 `sendPrompt()` 宿主依赖，所有交互本地化
- CSS 变量全部替换为硬编码 hex，修复 Netlify 部署透明背景 Bug
- SVG `preserveAspectRatio` 从 `slice` 改为 `meet`，地图完整显示
- Tab 视图改为 `position: absolute` 覆盖层，修复 `overflow: hidden` 裁切问题

---

## 📌 后续规划

- [ ] 接入真实餐厅数据库
- [ ] 对接 Anthropic API，实现真实 AI 推荐
- [ ] 接入高德地图 SDK，支持真实地理定位
- [ ] 用户账号系统，持久化收藏与打卡记录
- [ ] 微信小程序版本

---

## 📄 License

MIT
