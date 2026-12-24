# Adapter 停用说明

日期：2026-12-23 至 2026-12-24

## 现象

- 登录页 `https://auth.mind.adapter.com/` 显示 Oops! Something went wrong
- `mind.adapter.com`、`app.adapter.com` 同样打不开
- 返回 403，Cloudflare 边缘拦截，请求未到登录源站
- 官网和文档能打开
- MCP 接口能通，未登录时返回 401
- 本机 Adapter 插件已装，但只有登录入口，记忆工具未接上

## 处理

老蔡 2026-12-24 决定：Adapter 换成 GitHub 记忆档。  
以后先读 https://github.com/caidaxia0713/agent-memory ，不再把 Adapter 当记忆入口。

Adapter 侧此前没有成功登录，因此没有可迁出的 Adapter 云端记忆。
