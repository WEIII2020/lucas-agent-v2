# UI Cloning Pipeline · 参考手册

URL 或截图 → Design Spec → Vantage 风格代码，两条路线。

---

## 路线选择

| 目标 | 路线 | 工具 |
|------|------|------|
| 借鉴某设计的风格/结构 → 出 Vantage 组件 | **design-spec** | 无额外依赖 |
| 完整克隆一个网站 → 完整 Next.js 项目 | **clone-website** | 需 Chrome MCP |

---

## 路线 A · design-spec 三步流水线

### Step 1 · 抓取分析
- **URL 输入** → `web_fetch` 提取结构、颜色、字体、间距
- **截图输入** → 视觉拆解：颜色层级 / 布局网格 / 组件清单 / 特效识别

### Step 2 · 输出 Design Spec（Markdown）
```
## DESIGN SYSTEM TOKENS  — 颜色/字体/间距/圆角/阴影（精确 hex）
## LAYOUT STRUCTURE      — Section 划分/网格/max-width
## COMPONENT SPECS       — 每个组件逐层拆解 + mock data（≥6条）
## SPECIAL EFFECTS       — 精确 CSS 实现（非「看起来像」）
## RESPONSIVE            — 4 个断点的变化规则
## QUALITY CHECKLIST     — 自检清单
```

### Step 3 · 套用 Vantage 设计系统

| 原设计 | 替换为 Vantage |
|--------|--------------|
| 原品牌色 | `#FF5E0D`（brand-500）|
| 原背景色 | `#13161B`（gray-dark-900）|
| 原卡片背景 | `#22262F`（gray-dark-800）|
| 原文字色 | `#CECFD2`（gray-dark-300）|
| 原字体 | Inter Tight / DM Sans / Roboto Mono（数字）|

**保留**：布局结构、信息层级、交互逻辑、动效节奏

### 触发方式
```
"临摹这个" / "帮我还原这个"        → Step 1+2+3 全跑
"分析这个链接/截图"               → Step 1+2（只出 Spec）
"参考这个风格生成代码"            → Step 1（只提取风格）+ Step 3
"已有 spec，生成代码"             → 直接 Step 3
```

---

## 路线 B · clone-website

### 前提
Chrome MCP 已配置（`~/.claude.json` 中有 puppeteer）

### 用法
```bash
# 基础：克隆首页
/clone-website https://linear.app

# 指定范围（先编辑 TARGET.md）
Pages: ["/", "/pricing"]
Fidelity: high-fidelity
/clone-website
```

### 自动执行流程
1. 截图 + 提取设计 token + 模拟交互（scroll/click/hover/responsive）
2. 下载所有图片/字体资源
3. 为每个 section 生成组件 spec
4. 派发并行 sub-agent，每个 section 独立构建
5. 合并所有 worktree

**输出**：Next.js + shadcn/ui 完整项目

---

## 各灵感网站对应的提取策略

| 网站 | 重点提取 |
|------|---------|
| curated.design | 整体美学 + 配色 + 字体组合 |
| landing.love | Hero 结构 + CTA 布局 + Section 节奏 |
| saaspo.com | 信息架构 + 功能区块顺序 + 转化路径 |
| navbar.gallery | 导航结构 + 移动端折叠 + 高亮状态 |
| cta.gallery | 按钮层级 + 文案结构 + 视觉权重 |
| appmotion.design | 动效参数（duration/easing/trigger）|
| mobbin.com | App 流程 + 组件交互态 + 手势（移动端首选）|
| refero.design | 真实 SaaS 产品截图，按 Page Type / UX Pattern 搜索；Fintech 场景搜 "trading dashboard" / "financial data" / "dark mode fintech"；Web 端比 Mobbin 更全 |
| component.gallery | 组件变体 + 交互规范 + 命名约定 |
| hugeicons.com | 图标风格 + 线宽 + 填充/描边 |
