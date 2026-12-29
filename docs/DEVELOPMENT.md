# 开发说明

本文件收纳项目贡献者需要的改动配方、技能依据与版式来源；总纲见 `AGENTS.md`，设计细节见 `docs/DESIGN.md`。

## 改动配方

加内置预设：

1. 在 `src/themes.js` 写 CSS 常量，字体栈里拉丁字体放最前。
2. 往 `THEMES` 加一条，含 `id`、`label`、`labelEn`、`note`。
3. 跑 `npm test`，`presets-check` 会核对播种数量与顺序。
4. 用一次性 `MD2PDF_HOME` 重新生成 `samples/` 里的样张与 `docs/images/`。

改存储结构：

1. 扩写 `migrateLegacy()`，保证已有目录仍能打开。
2. 在 `scripts/presets-check.mjs` 加一条从旧目录开始的断言。
3. 迁移前后各导出同一份样张一次，核对字节数一致。

加路由：

1. 在 `index.js` 导出路径常量。
2. 在 `ctx.effect(() => ctx.webServer.register(...))` 里注册，并声明 `auth: 'required'`，由 WebServer 在 handler 前认证。
3. 记进 `docs/DESIGN.md` 的路由表。

## 所用技能

开发流程用 superpowers 技能组：

- `brainstorming`：需求成形，先定目标、边界与验收。
- `writing-plans`：把设计拆成可执行任务，写进 `specs/`（只留本地）。
- `executing-plans`：在当前会话按计划逐任务实现。
- `test-driven-development`：每个功能先写失败测试，再写实现。

插件契约以 dsh-doc 技能记录的 Host 服务（`webServer`、`tools`）、Client slot 与模块加载方式为准，不凭记忆写 API。

版式依据：

- GB/T 9704-2012《党政机关公文格式》。
- GB/T 7713.2-2022《学术论文编写规则》。
- GB/T 7714 用于参考文献著录，由作者写在正文中，插件不实现。
- MWEB 主题集（[imageslr/mweb-themes](https://github.com/imageslr/mweb-themes)）的公开设计参数，只取配色与字号阶梯。

## 环境事实

本机 desktop profile 用 link 安装；改 `src/` 或 `index.js` 后，可在插件管理器对 `include:md2pdf` 重新启用，重新组合后立即加载。只改 `client.js` 刷新页面即可。无法热更新时重启 DSH。打印优先走 DSH 客户端；没有客户端时启动 Chromium 浏览器。测试打印写在 `MD2PDF_HOME/test-print`。
