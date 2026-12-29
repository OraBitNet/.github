# 安全政策

## 报告漏洞

请不要通过公开 issue、讨论或拉取请求报告安全漏洞。

请打开受影响仓库的 **Security** 页面，选择 **Advisories**，再选择 **Report a vulnerability**。以下公开仓库已启用 GitHub 私密漏洞报告：

- [uiora](https://github.com/OraBitNet/uiora/security/advisories/new)
- [uiora-web](https://github.com/OraBitNet/uiora-web/security/advisories/new)
- [oranovel-api](https://github.com/OraBitNet/oranovel-api/security/advisories/new)
- [oranovel-web](https://github.com/OraBitNet/oranovel-web/security/advisories/new)

如果受影响仓库没有该入口，请通过[组织所有者 @Lexo0522](https://github.com/Lexo0522) 的 GitHub 公开资料联系维护者，先说明需要私密渠道，不要附带漏洞细节。

报告中请尽量包含：

- 受影响的仓库、组件、registry item 或页面
- 使用的框架与版本（Next.js / Vite / Go 等）
- 浏览器与操作系统（涉及前端时）
- 最小复现步骤
- 影响范围与可能的修复方向

我们会在确认问题后尽快回复，并在修复发布后更新本文件或对应仓库的 CHANGELOG。

## 范围

以下内容属于安全报告范围：

- uiora 组件源码中的 XSS、注入、焦点陷阱或安装后代码执行
- registry JSON、MCP、Skill 包的生成、分发与安装路径处理
- uiora-web 文档站、只读 MCP、Skills over MCP 与静态 Skill 安装包
- oranovel-api 与 oranovel-web 的接口、鉴权与依赖漏洞
- 可能影响使用方项目的构建或运行时问题

以下内容通常不在范围内：

- 使用方自行修改组件后引入的问题
- 与项目无关的第三方服务问题
- 仅影响开发环境的低风险告警
- 已经公开披露且没有新增影响面的问题
- 缺少可复现步骤或影响说明的自动化扫描结果

## 处理与披露

维护者会在确认问题后尽快回复，并视影响范围安排修复与发布。时间取决于严重性、复现质量和受影响项目数量，不承诺固定时限。

修复发布前，请避免公开漏洞细节。维护者会在可行时通过 GitHub Security Advisory 与你协调披露，并在公告中致谢。

## 支持的版本

各仓库以默认分支 `main` 的最新提交为准；已发布的版本不再单独维护安全分支。
