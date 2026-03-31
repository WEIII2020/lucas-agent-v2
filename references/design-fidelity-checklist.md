# Design Fidelity Checklist

当使用 `design-spec` 从参考网站生成代码时，必须通过以下检查清单，确保高还原度。

---

## ✅ 强制检查项（Critical）

### 1. Icon 规范
- [ ] **禁止使用 emoji 作为 icon**（❌ 💸 💳 📈）
- [ ] 必须使用 SVG icon 系统：
  - Heroicons (https://heroicons.com/)
  - Lucide (https://lucide.dev/)
  - Simple Icons (品牌 logo)
- [ ] Icon 尺寸一致（通常 24×24px 或 w-6 h-6）
- [ ] Icon 颜色使用设计系统 token

**示例：**
```html
<!-- ❌ 错误：使用 emoji -->
<div class="icon">💸</div>

<!-- ✅ 正确：使用 SVG -->
<div class="icon">
  <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
    <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10..."/>
  </svg>
</div>
```

### 2. 布局层级还原
- [ ] 页面结构拆解准确（Hero / Features / Pricing / Footer）
- [ ] 网格系统匹配（2列 / 3列 / 4列）
- [ ] 内容区域 max-width 接近原设计
- [ ] Section 之间的间距比例正确

### 3. 视觉权重还原
- [ ] 标题字号层级准确（H1 / H2 / H3）
- [ ] 字重对比还原（Bold vs Regular）
- [ ] 行高和字间距接近原设计
- [ ] 主次信息的颜色对比度准确

### 4. 间距比例还原
- [ ] Section 上下 padding 比例正确
- [ ] 卡片内边距还原
- [ ] 元素之间的 gap 符合原设计节奏
- [ ] 使用统一的间距系统（8px 基准）

### 5. 交互状态完整
- [ ] 所有可点击元素有 `cursor: pointer`
- [ ] 按钮有 hover / active / disabled 状态
- [ ] 卡片有 hover 提升效果
- [ ] Focus 状态符合可访问性标准

---

## 📊 还原度评分标准

| 评分 | 标准 | 说明 |
|------|------|------|
| **A+ (95-100%)** | 像素级还原 | 布局、间距、字体、颜色几乎完全一致 |
| **A (90-94%)** | 高度还原 | 核心视觉元素准确，细节有微小差异 |
| **B (80-89%)** | 良好还原 | 整体风格正确，但间距/字号有偏差 |
| **C (70-79%)** | 基本还原 | 结构正确，但视觉细节缺失较多 |
| **D (<70%)** | 还原度不足 | 仅模仿了大致布局，需要重做 |

---

## 🎨 品牌适配检查（Vantage）

将参考设计转换为 Vantage 品牌时：

### 颜色替换规则
| 原设计颜色 | Vantage Token | Hex 值 |
|-----------|--------------|--------|
| 主品牌色（任何） | `--vantage-primary` | #FF5E0D |
| 主品牌色 hover | `--vantage-primary-light` | #FF7A3D |
| 深色背景 | `--vantage-dark` | #13161B |
| 浅色背景 | `--bg-screen` | #FFFFFF |
| 主文字 | `--text-primary` | #0E0F0C |
| 次级文字 | `--text-secondary` | #454745 |
| 辅助文字 | `--text-tertiary` | #6A6C6A |

### 字体替换规则
| 原设计字体 | Vantage 字体 | 用途 |
|-----------|-------------|------|
| 任何 Sans-serif | Inter Tight | 标题、按钮 |
| 任何 Body 字体 | DM Sans | 正文 |
| 任何等宽字体 | Roboto Mono | 数字、代码 |

### 保留原设计的：
- ✅ 布局结构和网格比例
- ✅ 信息层级和阅读顺序
- ✅ 组件尺寸和间距比例
- ✅ 交互逻辑和动效节奏

---

## 🔍 生成后检查流程

### Step 1：目视检查
1. 在浏览器并排打开原设计和生成的页面
2. 对比以下关键点：
   - Hero 区域的高度和布局
   - 卡片的圆角和阴影
   - 按钮的大小和间距
   - 文字的大小和颜色

### Step 2：测量工具检查
使用浏览器开发者工具测量：
```
原设计 Hero 高度：600px
生成版本 Hero 高度：580px
偏差：-3.3%（可接受）
```

### Step 3：自动质检
运行以下命令：
```bash
Impeccable /critique
```

检查项：
- [ ] 无 emoji icon
- [ ] 所有交互元素有 cursor-pointer
- [ ] 响应式断点完整
- [ ] 颜色使用 CSS 变量（非硬编码）
- [ ] Hover 状态不造成布局偏移

### Step 4：移动端检查
在 Chrome DevTools 中测试：
- [ ] 375px (iPhone SE)
- [ ] 768px (iPad)
- [ ] 1024px (iPad Pro)
- [ ] 1440px (Desktop)

---

## 🛡️ 常见还原度问题 & 修复

### 问题 1：使用了 emoji icon
**检测：** 代码中出现 💸 💳 📈 等字符

**修复：**
```bash
# 搜索所有 emoji
grep -r "[^\x00-\x7F]" *.html

# 替换为 SVG
# 使用 Heroicons 或 Lucide 图标库
```

### 问题 2：间距比例不准确
**检测：** 视觉上感觉拥挤或稀疏

**修复：**
1. 确认原设计的间距基准单位（4px / 8px / 12px）
2. 使用 CSS 变量统一间距：
```css
:root {
  --space-xs: 8px;
  --space-sm: 16px;
  --space-md: 24px;
  --space-lg: 32px;
  --space-xl: 48px;
}
```

### 问题 3：视觉层级丢失
**检测：** 所有文字看起来一样重要

**修复：**
```css
/* 确保字号和字重层级 */
h1 { font-size: 48px; font-weight: 600; }
h2 { font-size: 32px; font-weight: 600; }
h3 { font-size: 24px; font-weight: 600; }
body { font-size: 16px; font-weight: 400; }
small { font-size: 14px; color: var(--text-tertiary); }
```

### 问题 4：交互反馈缺失
**检测：** 悬停时无变化

**修复：**
```css
.button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.card:hover {
  transform: translateY(-4px);
  border-color: var(--vantage-primary);
}
```

---

## 📋 Pre-Delivery Checklist

在交付生成的代码前，确认：

- [ ] ✅ 无 emoji icon（全部使用 SVG）
- [ ] ✅ 布局结构还原度 ≥ 90%
- [ ] ✅ 间距比例准确（±10% 以内）
- [ ] ✅ 视觉层级清晰（字号/字重/颜色）
- [ ] ✅ 所有交互元素有 cursor-pointer
- [ ] ✅ Hover 状态完整且不造成布局偏移
- [ ] ✅ 响应式断点测试通过
- [ ] ✅ 颜色使用 CSS 变量（非硬编码）
- [ ] ✅ 字体使用 Vantage 标准字体
- [ ] ✅ 已运行 Impeccable /critique 质检

---

## 🎯 目标还原度：≥ 90% (A 级)

**记住：**
- 像素级精确不是目标（A+ 可遇不可求）
- 90% 还原度是专业标准（A 级）
- 低于 80% 需要重做（C 级不可接受）

**优先级：**
1. 布局结构（最重要）
2. 视觉层级（次重要）
3. 间距比例
4. 交互反馈
5. 微动效（最不重要）
