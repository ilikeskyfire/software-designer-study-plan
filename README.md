# 软件设计师备考航线 · 2027 下半年

软考中级「软件设计师」46 周备考计划的可视化网站：倒计时、逐周打卡、里程碑、贯穿项目、本地资料索引、术语与决策记录。

## 在线预览

GitHub Pages：<https://ilikeskyfire.github.io/software-designer-study-plan/>

## 页面内容

- **首屏**：距 2027-11-06 预计开考倒计时、46 周刻度、关键数字、深色「本周任务」条
- **航线**：启动摸底 → 春节缓冲 → 专题突破 → 强化提升 → 真题冲刺 → 考前收口
- **46 周计划**：按阶段筛选，逐周打卡，进度保存在浏览器 `localStorage`
- **里程碑 M1–M5**：每个阶段的验收标准
- **贯穿项目**：Java Web 小项目的 10 个迭代与对应下午题型
- **资料库**：完整 `资料/`（68 个文件、471.6 MB）随仓库上线；点击文件夹展开目录，41 份 PDF 在页内弹层直接阅读，txt / md / png 也可页内查看
- **术语与决策记录**：GLOSSARY 与 ADR 0001–0003

## 本地预览

启动静态服务器（页内 PDF 阅读依赖相对路径）：

```bash
npx serve .
```

## 修改方式

- 计划内容（周安排、里程碑、项目、资料）都在 `index.html` 的 `WEEKS` 数据与静态区块里
- 打卡进度仅保存在当前浏览器，不会上传服务器
- 考试日期、报名时间以官方通知为准（页面内日期为 2027 年预测）

## 部署

仓库 Settings → Pages → Build and deployment → Source 选择 `Deploy from a branch`，Branch 选 `main` / `(root)` 并保存。推送到 `main` 后 GitHub Pages 自动重新发布；根目录 `.nojekyll` 用于跳过 Jekyll 处理大体积静态文件。

> 仓库包含约 472 MB 的备考 PDF，首次 clone 较慢；公开仓库传播教材与真题请自行评估版权风险。

## 设计

基于 [Oil UI](https://ui.oiloil.org/) 设计方法制作；仅自带一个 Instrument Serif 字体（OFL 许可），无外部 CDN 依赖。
