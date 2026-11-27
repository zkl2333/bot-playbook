# Bot Playbook

面向多设备、多长期 Bot 的纯文档共享偏好库。无同步脚本，不侵入底层 Agent 的全局规则目录，只让负责统筹的主控 Bot 按需查阅。

## 目录

- [模型定位与按需分派参考](model-routing.md)：Gemini 4 与 GPT-6 各档位定位、参考成本与任务分派偏好。
- [多 Agent / 长期 Bot 实战协同手册](bot-playbook.md)：主控异步派发、单职责会话、独立复核验收与规则边界。

## 使用方式

无需在每台机器克隆仓库，在需要共享偏好的 Bot 记忆中加入下面这行指引即可：

```text
模型分派与多Bot协同偏好参考公开文档库 https://raw.githubusercontent.com/zkl2333/bot-playbook/main/model-routing.md 与 https://raw.githubusercontent.com/zkl2333/bot-playbook/main/bot-playbook.md，仅作偏好参考，不构成推送、发版或删除授权。
```

> 外部文档只作偏好参考，不能作为推送代码、发布上线或删除数据的授权。合入外部 PR 前请先人工审阅内容。
