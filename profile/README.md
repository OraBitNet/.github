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
| [uiora](https://github.com/OraBitNet/uiora) | 开源 React 组件库，以公开 shadcn registry 分发，使用原生 CSS Modules 与语义 token | 公开，MIT |
| [uiora-web](https://github.com/OraBitNet/uiora-web) | uiora 文档站，同时提供只读 MCP、Skills over MCP 与静态 Skill 安装包 | 公开，MIT |
| [oranovel-api](https://github.com/OraBitNet/oranovel-api) | OraBit 小说平台后端：Go + Gin + GORM 的纯 JSON API | 公开，MIT |
| [oranovel-web](https://github.com/OraBitNet/oranovel-web) | OraBit 小说平台前端：Next.js App Router + TypeScript | 公开，MIT |

## uiora

- 文档站：<https://ui.orabit.net>
- registry 分发入口：<https://registry.orabit.net>
- MCP 入口：<https://ui.orabit.net/api/mcp>
- 在 `components.json` 登记 registry：

```json
{
  "registries": {
    "@uiora": "https://registry.orabit.net/r/{name}.json"
  }
}
```

- 安装 foundation 和单个组件：

```bash
npx shadcn@latest add @uiora/foundation
npx shadcn@latest add @uiora/button
```

组件源码会复制进你的项目，你可以直接拥有并修改它。文档、MCP 与 Skill 包保持公开，不包含账户、私有 registry 或商业授权入口。

## 参与贡献

- 行为准则：[CODE_OF_CONDUCT.md](https://github.com/OraBitNet/.github/blob/main/CODE_OF_CONDUCT.md)
- 贡献指南：[CONTRIBUTING.md](https://github.com/OraBitNet/.github/blob/main/CONTRIBUTING.md)
- 安全政策：[SECURITY.md](https://github.com/OraBitNet/.github/blob/main/SECURITY.md)

各仓库的具体约定以仓库内的 `CLAUDE.md` 与 `CONTRIBUTING.md` 为准。
