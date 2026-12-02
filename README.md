# Skills

可单独安装的 Agent Skills 集合。每项技能放在 `skills/<技能名>/` 下，目录里的 `SKILL.md` 定义适用场景和工作方式。

## 技能目录

| 技能 | 适用场景 |
| --- | --- |
| [guided-troubleshooting · 交互式故障排查](skills/guided-troubleshooting/SKILL.md) | 你操作现场环境，助手每轮只给一个检查，读完你的结果再决定下一步。 |

## 在 Codex 中使用

在 Codex 对话里按目录安装需要的技能。例如：

```text
$skill-installer 安装 https://github.com/GEMINI1999/skills/tree/main/skills/guided-troubleshooting
```

安装后可以这样开始：

> $guided-troubleshooting 页面上看到的数据和数据库对不上。一次给我一个检查，我贴结果，你再分析。
