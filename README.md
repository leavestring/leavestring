# 你好，我是 leavestring 👋

软件工程本科在读，关注 **AI Agent 应用开发与 RAG**，尤其是工具调用、混合检索、重排和问答评测。最近在维护弦码 CLI 和 CareerMind，也会做一些 Windows 桌面工具。

**实习意向：正在寻找武汉的 AI Agent 应用开发方向实习，也关注 RAG 知识库构建与检索优化相关岗位。** 欢迎交流实习机会。

If you would like further opportunities for discussion, please feel free to reach out via email- xyu35444@gamil.com

## 个人项目

### String Code CLI · 弦码终端版

面向 **Windows Terminal 和 PowerShell** 的编程 Agent。接入自己的 OpenAI 兼容模型后，可以搜索工作区、预览文件改动、按审批模式执行 PowerShell，并恢复之前的会话。

在 PowerShell 运行 `npm install -g stringcode-cli`，然后在项目目录运行 `stringcode`。需要 Windows 和 Node.js 24+。 [源码](https://github.com/leavestring/stringcode-cli) · [npm](https://www.npmjs.com/package/stringcode-cli) · [版本发布](https://github.com/leavestring/stringcode-cli/releases)

### CareerMind · 大学生求职决策系统（Advanced RAG）

面向实习和校招，按届别、学历和到岗要求筛选岗位，比较招聘条件，并给出可追溯的引用。使用混合检索与 BGE 重排；资料不足时明确提示，不把未知条件当作满足。

[源码](https://github.com/leavestring/CareerMind-RAG) · [Hugging Face 评测样例](https://huggingface.co/datasets/leavestring/careermind-job-rag-synthetic) · [技术文章：检索到了，为什么还是答错？](https://huggingface.co/datasets/leavestring/careermind-job-rag-synthetic/blob/main/careermind-rag-case-study.md)

### 其他项目

- **WenMind** 把中文名言放进 Windows 11 任务栏，点击即可查看全文、作者和出处。 [WenMind-Taskbar](https://github.com/leavestring/WenMind-Taskbar)
- **MusicEdgeX** 把同步歌词和播放控制放在 Windows 屏幕边缘，鼠标悬停即可展开。 [MusicEdgeX](https://github.com/leavestring/MusicEdgeX)
- **ChatWithDeepseek** 基于 DeepSeek 开源聊天示例的双协议客户端，支持 DeepSeek 官方 API 和 OpenAI 兼容模型，提供 Android 测试包。 [ChatWithDeepseek](https://github.com/leavestring/ChatWithDeepseek)

## 开源贡献

### 已合并

- **particle-agent** 统一校验 SQLite 记忆查询的 `limit` 参数，补充 16 项回归测试。 [PR #13](https://github.com/codewithzubair07/particle-agent/pull/13)
- **awesome-dsh-plugin** 将我开发的 DSH 背景主题插件收录进官方插件列表。 [插件源码](https://github.com/leavestring/awesome-dsh-background-plugin) · [PR #1071](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/1071)

### 进行中

- **Hermes Agent** 让桌面端已保存的 API Key 可以直接删除，保留二次确认和配置档隔离，并补充界面交互测试。 [PR #152606](https://github.com/NousResearch/hermes-agent/pull/152606)
- **Hermes Agent** 修复桌面端 Messaging 设置中的凭据文档链接，让它通过 Electron 的外部链接桥接在系统浏览器打开。沿用原贡献者的提交，并补充回归断言。 [PR #153364](https://github.com/NousResearch/hermes-agent/pull/153364)
- **nanobrowser** 修复远程 OpenAI 兼容端点缺少 API Key 时的配置错误提示，并保留本机回环端点免密连接。 [PR #386](https://github.com/nanobrowser/nanobrowser/pull/386)

### 代码审查与设计讨论

- **mcp-use** 在 Windows 上对照测试主分支和 PR，验证 `file:` loader、路径分隔符和 CRLF 相关修复，并指出未启用开发者模式时仍存在的符号链接权限问题。 [验证评论](https://github.com/mcp-use/mcp-use/pull/2699#issuecomment-6785370598)
- **mcp-use** 为 MCP Apps 重新部署后命中旧视图缓存的问题提出可配置的资源 URI。维护者采用自动 build-ID 版本化并合并，原提案随之关闭。 [设计提案 #3062](https://github.com/mcp-use/mcp-use/pull/3062) · [上游实现 #3069](https://github.com/mcp-use/mcp-use/pull/3069)
