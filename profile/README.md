<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OraBitNet/.github/main/assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/OraBitNet/.github/main/assets/banner-light.png">
  <img alt="Ora — Build interfaces that feel finished." src="https://raw.githubusercontent.com/OraBitNet/.github/main/assets/banner-light.png">
</picture>

# OraBitNet

OraBitNet 维护 Ora 系列项目：一套面向 React 的组件库 **uiora**，以及一个小说创作与阅读平台 **oranovel**。

## 项目一览

| 仓库 | 说明 | 状态 |
| --- | --- | --- |
| [uiora](https://github.com/OraBitNet/uiora) | 开源 React 组件库，以 shadcn registry 分发：原生 CSS Modules + 语义 token，不使用 Tailwind | 公开，MIT |
| [uiora-web](https://github.com/OraBitNet/uiora-web) | uiora 文档站：组件示例、Props 表、可访问性说明与安装指南 | 公开，MIT |
| `uiora-pro` | uiora Pro 组件：仅通过授权通道发放的私有 registry | 私有 |
| [oranovel-api](https://github.com/OraBitNet/oranovel-api) | OraBit 小说平台后端：Go + Gin + GORM 的纯 JSON API | 公开，MIT |
| [oranovel-web](https://github.com/OraBitNet/oranovel-web) | OraBit 小说平台前端：Next.js App Router + TypeScript | 公开，MIT |

## uiora

- 文档站：<https://ui.orabit.net>
- registry 分发入口：<https://registry.orabit.net>
- 安装单个组件：

```bash
npx shadcn@latest add @uiora/button
```

uiora 当前提供 135 个 free 组件与 24 个区块（共 159 个 registry 条目），覆盖基础、按钮、文本输入、选择、浮层、导航、图表、认证、设置等分类。组件源码会被复制进你的项目，你可以直接拥有并修改它。

## 参与贡献

- 行为准则：[CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
- 贡献指南：[CONTRIBUTING.md](./CONTRIBUTING.md)
- 安全政策：[SECURITY.md](./SECURITY.md)

各仓库的具体约定以仓库内的 `CLAUDE.md` 与 `CONTRIBUTING.md` 为准。
