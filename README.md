# 老蔡 · Agent 记忆档

这是各 agent 共用的长期记忆库。2026-12-24 起，Adapter 不再作为记忆入口，改在本仓库读写。

- 仓库：https://github.com/caidaxia0713/agent-memory
- 可见性：私有
- 本机副本：`E:\grok build\记忆档`

## 其他 agent 怎么建档

把下面这段交给对方即可：

```
记忆档地址：https://github.com/caidaxia0713/agent-memory
先读 README.md、PROTOCOL.md、INDEX.md。
只在 agents/<你的名字>/ 下建档和更新。
不要写入密码、令牌、密钥、真实案卷原文。
写完后更新 INDEX.md 里自己的条目，再提交推送。
```

本机已登录 GitHub 账号 `caidaxia0713` 的 agent，可直接 clone / pull / push。  
其他机器或其他 GitHub 账号，需要老蔡先把该账号加为仓库协作者。

## 目录

| 路径 | 用途 |
|---|---|
| `PROTOCOL.md` | 读写纪律 |
| `INDEX.md` | 总目录，先看这里 |
| `shared/` | 全体共用：身份、路径、习惯、现行决定 |
| `agents/grok-build/` | Grok Build 已迁入的记忆 |
| `agents/_inbox/` | 其他 agent 尚未认领目录时，先把说明放到这里 |

## 不要放进来的东西

- 密码、令牌、API Key、订阅链接
- 真实案卷原件、案件结果全文
- 未脱敏的当事人信息
