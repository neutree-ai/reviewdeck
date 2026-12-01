# reviewdeck

[English](README.md) | 简体中文

通过 LLM 分组，把大型 PR diff 拆分为可评审的子补丁。

## 状态

`reviewdeck` 是首次公开发布所使用的产品名称。

## 安装 CLI

临时使用：

```bash
npx reviewdeck@^0.6.0 index pr.diff
```

或者安装到其他仓库中：

```bash
npm install -D reviewdeck
```

## 安装 Skill

本仓库在 `skills/reviewdeck` 下提供了标准 skill，外部用户可以通过 `npx skills add` 安装：

```bash
npx skills add neutree-ai/reviewdeck --skill reviewdeck
```

常用变体：

```bash
# 先列出仓库中的 skill
npx skills add neutree-ai/reviewdeck --list

# 安装到全局而不是当前项目
npx skills add neutree-ai/reviewdeck --skill reviewdeck --global
```

## 评审一个 PR

在**被评审的仓库**里运行 `gh pr diff`，而不是在 reviewdeck 的 checkout 中：

```bash
gh pr diff 123 > pr.diff
npx reviewdeck@^0.6.0 index pr.diff > pr.index.txt
```

让智能体使用 `reviewdeck` skill，把索引后的变更整理为拆分元数据 JSON（split metadata），然后：

```bash
cat split.json | npx reviewdeck@^0.6.0 split pr.diff - -o output/
npx reviewdeck@^0.6.0 render output/
```

如果目标是评审 PR，`render` 是 `split` 之后常规的下一步；`split` 只用来验证子补丁有效且顺序正确。
`render` 的定位是产出供人评审的 UI 或产物，而不是用自动结论取代人工评审。
生成拆分元数据时，skill 可以遵循轻量的评审模式，例如 `deps-first`（依赖优先）或 `tests/docs-first`（测试/文档优先）；用户没有明确偏好的情况下，默认使用 `deps-first`。
拆分元数据中的描述，最有价值的是说明这些变更为什么被分到一组，以及评审人在这一步应该重点验证什么。
拆分元数据还可以包含可选的组级 `draftComments`，`render` 会把它们以内联草稿的形式展示给人工评审人，由其决定采纳或拒绝。
`render` 提交时会打印一个 JSON 对象，包含最终的 `comments` 和 `draftComments` 的状态，智能体据此判断哪些草稿被采纳，再决定是否把它们回发到 PR。

## 在 NAP 上作为多用户应用运行

`reviewdeck serve` 也可以作为 [NAP](https://github.com/neutree-ai/agent-platform) 上的一个应用：每个 reviewdeck 用户在 NAP 工作区里都有自己的评审智能体，只需在 App Spec 中声明一次。

- 用户在 `/app` 登录，粘贴 PR/MR 链接，与自己的智能体对话。智能体拆分 diff、创建评审并回复链接，然后结束本轮。
- 用户提交评审时，reviewdeck 会向该对话发送一条消息，智能体再使用用户自己的 git token 把评论回发到 PR/MR。
- 智能体通过 NAP 的 MCP 代理调用 `/mcp`。NAP 为每次调用标记来源用户（`X-Platform-Caller`），因此工作区中无需保存任何 reviewdeck 凭据。OAuth MCP 客户端的使用方式保持不变。

智能体的 spec、prompt 和 skill 位于 [`nap/`](nap/)。部署方式：

1. NAP 管理员注册该应用（client id 为 `reviewdeck`），并向其团队共享一个模型提供方。
2. 在服务器运行处设置 `RD_NAP_URL`、`RD_NAP_CLIENT_ID`、`RD_NAP_CLIENT_SECRET`（部署时还需 `RD_NAP_PROVIDER`、`RD_NAP_MODEL`、`BASE_URL`）。
3. `node nap/deploy.ts` 查看部署计划；`node nap/deploy.ts --apply` 发布 prompt 和 skill 并应用 spec。

## 开发

```bash
vp install
vp test            # 运行测试
vp check           # 格式化 + lint + 类型检查
npm run lint       # 完整质量流水线
npm run pack:dry-run
```
