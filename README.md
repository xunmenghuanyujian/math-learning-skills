# 数学探索 · Math Learning Skills

两种中文数学学习模式，适用于 Codex。你可以先尝试自己的解法，再决定希望得到多少帮助。

| 模式 | 适合什么时候用 | 试着这样开场 |
| --- | --- | --- |
| [B · 引导探索](math-b/SKILL.md) | 有点思路，但不知道下一步怎么走 | `$math-b 我想自己推导等比数列求和公式，卡住时给我一个提示。` |
| [C · 自主探索](math-c/SKILL.md) | 想自己发明方法，最后再看已有理论 | `$math-c 给我一道平面几何探索题，先只给题目。` |

## 同一道题，两种玩法

> 一张透明纸绕原点旋转，纸上的点 (5, 0) 转到了 (4, 3)。点 (2, 1) 会转到哪里？

**想先自己试？** 把上面这道题发给 Codex，在前面加上 `$math-c`。可以用图、语言或算式描述你的想法。

<details>
<summary>展开看看 B 和 C 可能怎样回应（含提示）</summary>

**B 模式**　如果你试过后卡住了，可能会得到一个问题。“沿横轴走 5 格，转后相当于向右走 4 格、向上走 3 格。那原来走 1 格呢？”

**C 模式**　开始时只给题目。假如你提出用两个圆的交点定位，可能会听到这样的追问。“把 (2, 1) 换成 (2, −1)，它到原点和 (5, 0) 的距离会变化吗？”

这些是示例，实际提示会随你的尝试变化。

</details>

中途想多要一点帮助，可以说“切换到 B，接着我刚才的做法”。想自己继续，可以说“切换到 C，先别提示”。两种模式下都可以要求完整讲解。

## 下载与安装

1. 在仓库首页选择 **Code → Download ZIP**，解压后找到 `math-b` 和 `math-c` 两个文件夹。可以只选其中一个。[GitHub 下载说明](https://docs.github.com/zh/repositories/working-with-files/using-files/downloading-files-from-github)
2. 先查看所选文件夹里的 `SKILL.md`。确认内容后，将整个技能文件夹复制到下表中的一个位置。目录不存在时可新建。若已有同名技能，先比较内容，避免覆盖自己的修改。
3. 打开 Codex，在输入框里输入 `$math-b` 或 `$math-c` 选择技能，再输入你的题目。若暂时看不到，重启 Codex 后再试。

| 使用范围 | 放置位置 |
| --- | --- |
| 当前用户的所有项目（Windows） | `%USERPROFILE%\.agents\skills\` |
| 当前用户的所有项目（macOS / Linux） | `~/.agents/skills/` |
| 只在当前项目中使用 | 项目根目录下的 `.agents/skills/` |

目录层级可以参考下面的例子。每个技能文件夹直接放在 `skills` 下。

```text
.agents/
└── skills/
    ├── math-b/
    │   ├── SKILL.md
    │   └── agents/openai.yaml
    └── math-c/
        ├── SKILL.md
        └── agents/openai.yaml
```

这两个技能只包含文字指令和界面信息，无需运行安装脚本。关于技能的加载位置和调用方式，参见 [OpenAI 技能文档](https://learn.chatgpt.com/docs/build-skills)。
