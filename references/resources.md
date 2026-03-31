# 灵感 & 参考资源库

按场景快速匹配最合适的参考网站。

---

## 速查表

| 场景 | 推荐网站 | 链接 |
|------|---------|------|
| 找整体美学方向 / 风格参考 | curated.design | https://curated.design |
| 做 Landing Page / 活动页 | landing.love | https://landing.love |
| 研究 SaaS 产品信息架构 | saaspo.com | https://saaspo.com |
| 设计导航栏 | navbar.gallery | https://navbar.gallery |
| 设计 CTA / 转化区块 | cta.gallery | https://cta.gallery |
| 找动效参考 / Micro-interaction | appmotion.design | https://appmotion.design |
| 找 App UI 截图（iOS/Android）| Mobbin | https://mobbin.com/?via=abraham |
| 研究真实产品设计 / Web + iOS 截图 | Refero | https://refero.design |
| 研究品牌升级 / Before-After | rebrand.gallery | https://rebrand.gallery |
| 找图标 | HugeIcons | https://hugeicons.com/?via=Abraham |
| 研究组件规范 / 设计系统 | component.gallery | https://component.gallery |

---

## 使用建议

找到参考后，两种用法：

**用法 1 — 截图上传给 Claude**
```
我在 [网站] 找到这个设计，
我喜欢它的 [布局结构/颜色处理/信息密度]。
分析核心设计决策，提取可移植到 Vantage 的元素，
然后生成 [组件名]。

技术栈：React + Tailwind
品牌约束：#FF5E0D 主色 / #13161B 背景
[上传截图]
```

**用法 2 — 直接给 URL 跑 design-spec**
```
临摹这个页面，套 Vantage 设计系统生成代码：
https://[网址]
```

---

## Fintech 专项资源

做交易所 / CFD 产品时的额外参考来源：
- **Refero** → 搜索 "fintech" / "trading" / "dashboard"，有真实 SaaS 产品的 Web + iOS 截图，按 Page Type 和 UX Pattern 分类，比 Mobbin 更侧重桌面端
- **Mobbin** → 搜索 Fintech / Trading / Crypto 分类，有 Binance、Coinbase、Robinhood 完整流程截图（移动端更强）
- **component.gallery** → 搜索 Data Table、Chart、Form，找金融产品组件规范
- **直接截图竞品** → Binance App、OKX、Bybit、eToro，配合 `design-spec` 分析结构

**Refero vs Mobbin 怎么选：**
- 要找真实 Web SaaS / Dashboard → Refero（32,000+ 截图，Web 端更全）
- 要找 App 完整操作流程 → Mobbin（iOS/Android，支持 flow 浏览）
