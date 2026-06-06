# ai-agent-demo

基于 [LangChain.js](https://js.langchain.com/) 的 AI Agent 学习示例，演示如何调用大模型及 Tool Calling（工具调用）流程。

## 功能

- **hello-langChain**：最简 LangChain 调用示例
- **tool-file-read**：定义 `read_file` 工具，演示完整的 tool calling 循环（模型决策 → 执行工具 → 再次调用模型生成回复）

## 环境要求

- Node.js >= 18
- 兼容 OpenAI API 的大模型服务（示例使用阿里云 DashScope / 通义千问）

## 快速开始

```bash
cd tool-test

# 安装依赖
npm install

# 复制环境变量配置
cp .env.example .env

# 编辑 .env，填入你的 API Key
# OPENAI_API_KEY=你的 api key
# OPENAI_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
# MODEL_NAME=qwen3.7-max

# 运行 Hello LangChain 示例
node src/hello-langChain.mjs

# 运行 Tool Calling 读文件示例
node src/tool-file-read.mjs
```

## 项目结构

```
ai-demo/
└── tool-test/                # LangChain 示例代码
    ├── src/
    │   ├── hello-langChain.mjs   # 基础模型调用
    │   └── tool-file-read.mjs    # 工具调用 + 读文件示例
    ├── .env.example              # 环境变量模板
    └── package.json
```

## 注意事项

- `.env` 文件包含 API Key，已被 `.gitignore` 忽略，请勿提交到 Git
- `tool-file-read.mjs` 中模型无法直接读本地文件，需由脚本执行工具并将结果通过 `ToolMessage` 回传给模型

## License

ISC
