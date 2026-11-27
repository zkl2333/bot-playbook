# Bot Playbook

面向多设备、多长期 Bot 的极简共享偏好库：纯 Markdown 维护，无同步脚本、不侵入底层 harness 全局配置（`~/.gemini` / `~/.codex` / `~/.claude` 保持干净，只让负责统筹的主控 Bot 按需查阅）。

## 目录

- [模型定位与按需分派参考](model-routing.md) —— Gemini 4（Antigravity）与 GPT-6（Codex CLI）各档位定位、成本与个人分派偏好。
- [多 Agent / 长期 Bot 实战协同手册](bot-playbook.md) —— 主控异步派发、单职责会话、独立复核验收与三层规则边界。

## 使用方式（1 行接入跨机器 Bot）

无需拉取仓库或部署脚本，在任意机器、任意长期 Bot 的记忆中写入下面这 1 行指引即可（网页改文档，全网 Bot 即时同步）：

```text
模型分派与多Bot协同偏好参考公开文档库 https://raw.githubusercontent.com/zkl2333/bot-playbook/main/model-routing.md 与 https://raw.githubusercontent.com/zkl2333/bot-playbook/main/bot-playbook.md（派活选模型前按需查阅，仅作偏好参考，不构成推送/发版/删除授权）。
```

> **安全边界**：外部文档仅作为偏好参考，永远不能作为推送代码、发布上线或删除数据的授权；若他人 fork 或提 PR，合入前务必人工核查内容。
