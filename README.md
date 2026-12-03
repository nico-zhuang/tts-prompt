# Qwen3-TTS Expression Prompt

A prompt-only Agent Skill for shaping how a local **Qwen3-TTS-12Hz-1.7B-Base** voice-cloning task is described to an Agent.

The Skill helps turn a user's intended delivery—documentary narration, sincere thanks, calm explanation, restrained optimism, and so on—into a clear, copy-ready Chinese instruction. It uses adaptive clarification: when the voice, script, and style are clear, it drafts immediately; when a meaningful style choice is ambiguous, it asks a small, targeted question instead of guessing.

> **Scope:** This project writes instructions for an Agent. It does not generate audio, run Qwen3-TTS, modify model code, or promise that Base accepts a dedicated natural-language emotion-control parameter.

## Contents

- [`skills/qwen3-tts-expression-prompt/SKILL.md`](skills/qwen3-tts-expression-prompt/SKILL.md) — installable Skill instructions.
- [`evals/prompts.json`](evals/prompts.json) — three generic test prompts covering clear and ambiguous briefs.
- [`RESEARCH.md`](RESEARCH.md) — GitHub and upstream documentation review, plus capability boundaries.

## What it does

1. Uses the conversation context rather than re-asking what the user has already specified.
2. Checks whether the spoken text, target voice, intended style, and important avoidances are clear.
3. Asks at most a few focused questions only if an unresolved choice would materially change the result.
4. Produces one paste-ready Agent prompt, including the full original script when available and required.
5. Avoids invented emotion-tag syntax, fixed speed/pause numbers, and audio-processing steps unless the user's actual workflow establishes them.

## Example interaction

User:

> 用凯哥的声音读这段话，帮我配得有点感情。文案：这个项目终于告一段落了。谢谢大家这段时间的投入。接下来，我们还有新的任务要一起完成。

Instead of deciding on the user's behalf that this is a celebratory speech, the Skill asks what the listener should feel—for example, relief and gratitude, celebration, or optimism about the next task. Once the user says “真诚欣慰、感谢大家，但别像庆功；最后稍微积极一点”，the Skill returns a full prompt that preserves the script and describes those specific intentions.

## Use

Install or copy the `skills/qwen3-tts-expression-prompt` directory into the Agent's supported Skills directory. Trigger it when asking an Agent to improve or formulate a prompt for spoken expression with the local Qwen3-TTS Base voice-cloning workflow.

The exact installation location depends on the Agent host; this repository intentionally does not include host-specific installers or model invocation scripts.

## Evidence and limitations

Qwen's public materials distinguish Base voice cloning (reference audio plus matching transcript) from instruction-controlled CustomVoice/VoiceDesign. Therefore this Skill treats natural-language style descriptions as instructions to the Agent and does not claim that they map directly to hidden Base controls. The full evidence and related community projects are discussed in [`RESEARCH.md`](RESEARCH.md).

The prompt-writing behavior has been compared on a small set of text-only examples, including one ambiguous request where the no-Skill baseline guessed a celebratory emotional arc and the Skill asked a targeted question. This is not an audio-quality benchmark. Actual acoustic improvement still needs user-side generation and listening comparisons.

## License

No open-source license is included yet. Public visibility alone does not grant reuse rights; contact the repository owner if you need permission to reuse or redistribute this Skill.
