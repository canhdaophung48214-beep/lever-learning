# Lever Learning (杠杆学习法) — OpenCode Skill

自我生成型认知的七个底层杠杆。基于"有效的认知生长是长出来的，而不是被教出来的"这一核心信念，将学习冲动转化为按杠杆结构组织的最小可执行行动。

Seven bottom-up levers for self-generated cognition. Based on the core belief that effective cognitive growth is *grown*, not *taught*.

## 七个杠杆 / The Seven Levers

| # | 杠杆 Lever | 作用 Role |
|---|---|---|
| 1 | 问题锚定法 Problem Anchoring | 设定入口，确定方向 (entry & direction) |
| 2 | 知行迭代律 Know-Do Iteration | 提供动能，让认知在轨道上滚动 (momentum) |
| 3 | 思想凝固术 Thought Solidification | 锁定坐标点，可检索、可纵向比对 (checkpoint) |
| 4 | 安全撤退协议 Safe Retreat Protocol | 安全阀，投入无需畏惧沉没成本 (safety valve) |
| 5 | 碰撞过滤器 Collision Filter | 导航校正，防止认知自循环锁死 (correction) |
| 6 | 纵向嵌入法 Longitudinal Embedding | 意义底座，拉伸时间尺度消解焦虑 (meaning) |
| 7 | 切片爆破术 Slice Blasting | 持续注入新材料，避免燃料耗尽 (fuel) |

核心认知转换：从"追求正确"转向"追求生长"，接受从不完美开始。

Core shift: from *pursuing correctness* to *pursuing growth*.

## 安装 / Installation

### 方式一：直接下载（推荐 / Recommended）

把 `SKILL.md` 放到你的 skill 目录：

```powershell
# Windows
New-Item -ItemType Directory -Path "$env:USERPROFILE\.config\opencode\skills\lever-learning" -Force
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/canhdaophung48214-beep/lever-learning/main/SKILL.md" -OutFile "$env:USERPROFILE\.config\opencode\skills\lever-learning\SKILL.md"
```

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/skills/lever-learning
curl -o ~/.config/opencode/skills/lever-learning/SKILL.md https://raw.githubusercontent.com/canhdaophung48214-beep/lever-learning/main/SKILL.md
```

### 方式二：通过 skills.urls 引用（克隆项目/仓库时）

在 `opencode.json` 中添加：

```json
{
  "skills": {
    "urls": ["https://raw.githubusercontent.com/canhdaophung48214-beep/lever-learning/main/SKILL.md"]
  }
}
```

安装后重启 opencode 生效。该 skill 自动触发——当用户询问问题或表达学习诉求时，按七个杠杆把问题转化为最小可执行的学习行动。

## 使用方式 / Usage

触发后执行三步：

1. **状态诊断**：将用户的提问/学习冲动映射到 7 种状态与对应杠杆
2. **杠杆应用**：只选最匹配的 1-2 个杠杆，输出"问题定位 → 本周最小行动 → 复盘问题 → 撤出信号"
3. **一周节奏**：以一周为周期实践所选杠杆，下周换下一个

执行纪律：正常提问先正常回答，结束后轻量引入杠杆；行动必须是"当天能完成、有现实反馈"的，拒绝"继续学习/加深理解"这类空泛建议；"值不值得学"类犹豫一律引导到安全撤退协议。

## License

MIT
