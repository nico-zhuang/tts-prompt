# TTS Prompt

[中文](#中文) · [English](#english)

## 中文

一个专为本地 **Qwen3-TTS-12Hz-1.7B-Base** 音色克隆工作流设计的提示词 Skill。它帮助用户把想要的旁白或朗读风格，整理成可以直接交给 Agent 的清晰提示词。

Skill 会先判断需求是否明确：文案、目标音色和听感都清楚时，直接生成完整提示词；如果“更有感情”之类的要求仍有多种可能，就先问一两个关键问题，而不是替用户猜成庆祝、煽情或激昂。

> **范围说明：** 本项目只优化发给 Agent 的提示词，不生成音频、不运行或修改模型，也不声称 Base 模型支持未经证实的情绪参数。

### 能做什么

- 根据使用场景、听众和用户希望留下的感受，定义语气、表达方式、重音及情绪变化。
- 已知信息充分时直接产出；关键听感意图含糊或互相矛盾时，进行少量、有针对性的澄清。
- 用户提供了完整文案时，将原文完整放进提示词，未经允许不增删改写。
- 避免虚构情绪标签、固定语速/停顿数值或音频处理步骤。

### 示例

用户：

> 用我指定的说话人音色读这段话，帮我配得有点感情。文案：这个项目终于告一段落了。谢谢大家这段时间的投入。接下来，我们还有新的任务要一起完成。

Skill 不会直接猜成庆功致辞，而会先问：希望听众听完主要感受到的是阶段完成后的欣慰和感谢、庆祝的喜悦，还是迎接下一项任务的积极期待？用户明确“真诚欣慰、感谢大家，但别像庆功；最后稍微积极一点”后，再整理成完整提示词。

### 文件

- [`skills/tts-prompt/SKILL.md`](skills/tts-prompt/SKILL.md)：可安装的 Skill 指令。
- [`evals/prompts.json`](evals/prompts.json)：覆盖明确和模糊需求的测试提示词。
- [`RESEARCH.md`](RESEARCH.md)：上游模型文档、GitHub 同类 Skill 调研及能力边界。

### 安装

将 `skills/tts-prompt` 目录复制到 Agent 支持的 Skills 目录。具体安装位置因 Agent 宿主而异；本仓库不包含模型调用脚本或特定宿主的安装器。

### 依据与局限

Qwen 官方资料把 Base 音色克隆（参考音频与对应文本）和 CustomVoice/VoiceDesign 的指令控制分别描述。因此，本 Skill 将自然语言风格要求写给 Agent，但不宣称这些文字必然直接控制 Base 模型的内部参数。

目前完成的是小规模**文本提示词**对照，不是音频质量评测。对于模糊需求，Skill 的价值在于先澄清情绪方向、避免 Agent 擅自脑补；音质或表达效果是否改善，仍需用实际生成结果进行听感比较。详细依据见 [`RESEARCH.md`](RESEARCH.md)。

### 许可证

当前仓库未附开源许可证。仓库公开不等于授予复用或再分发权；如需使用或分发，请联系仓库所有者。

## English

A prompt-writing Agent Skill for local **Qwen3-TTS-12Hz-1.7B-Base** voice-cloning workflows. It helps users turn an intended narration or reading style into a clear, paste-ready instruction for their Agent.

The Skill first checks whether the brief is specific enough. When the script, target voice, and desired delivery are clear, it drafts the complete prompt directly. When a request such as “make it more emotional” could mean several things, it asks one or two focused questions rather than guessing at celebration, sentimentality, or high energy.

> **Scope:** This project only improves prompts sent to an Agent. It does not generate audio, run or modify the model, or claim that Base supports unverified emotion-control parameters.

### What it does

- Clarifies tone, delivery, emphasis, and emotional changes from the use case, audience, and intended listener effect.
- Drafts immediately when the brief is sufficient; asks a small number of targeted questions only when a material style choice is unclear or contradictory.
- Includes the full supplied script when available and preserves it unless the user authorizes edits.
- Avoids invented emotion tags, fixed speed/pause numbers, and audio-processing instructions.

### Example

User:

> Use my selected speaker's voice and make this sound a little more emotional. Script: The project has finally come to a close. Thank you for everyone's effort during this time. Next, we have new work to take on together.

Instead of assuming this should sound like a celebration, the Skill asks what listeners should feel: relief and gratitude, celebratory joy, or optimism about the next task. After the user clarifies “sincere and relieved, grateful but not celebratory, with a slightly positive ending,” the Skill writes the complete prompt.

### Files

- [`skills/tts-prompt/SKILL.md`](skills/tts-prompt/SKILL.md): installable Skill instructions.
- [`evals/prompts.json`](evals/prompts.json): test prompts covering clear and ambiguous briefs.
- [`RESEARCH.md`](RESEARCH.md): upstream documentation, related GitHub Skills, and capability boundaries.

### Installation

Copy the `skills/tts-prompt` directory into a Skills directory supported by your Agent host. The exact location varies by host. This repository intentionally includes no model invocation scripts or host-specific installer.

### Evidence and limitations

Qwen's public documentation distinguishes Base voice cloning (reference audio plus matching transcript) from instruction control in CustomVoice/VoiceDesign. This Skill writes natural-language style guidance for the Agent, but does not claim that such wording directly controls hidden Base-model parameters.

The current evaluation is a small **text-prompt comparison**, not an audio-quality benchmark. For ambiguous requests, the demonstrated value is clarifying emotional intent instead of having the Agent invent it. Whether the generated audio actually improves still requires listening comparisons of real outputs. See [`RESEARCH.md`](RESEARCH.md) for details.

### License

No open-source license is currently included. Public visibility does not grant reuse or redistribution rights; contact the repository owner if you need permission.
