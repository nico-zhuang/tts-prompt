# Research notes

## Intended scope

This repository addresses one narrow problem: helping a user express the desired voice style in a prompt sent to an Agent for a local Qwen3-TTS-12Hz-1.7B-Base voice-cloning task. It does not operate the synthesis model.

## Upstream model evidence

The [Qwen3-TTS official README](https://github.com/QwenLM/Qwen3-TTS) demonstrates Base cloning with a reference audio clip and its transcript. Its model table lists instruction control for CustomVoice and VoiceDesign, but not Base. The [MLX-Audio Qwen3-TTS guide](https://github.com/Blaizzy/mlx-audio/blob/main/mlx_audio/tts/models/qwen3_tts/README.md) likewise gives separate Base-cloning and CustomVoice emotion-control examples.

These references justify an important limitation: the Skill must not invent a Base `instruct` field, special emotion tags, or guaranteed controls. User-facing style language may shape how the Agent interprets and structures the request, but direct effects on Base audio are not guaranteed by these sources.

## Similar GitHub Skills reviewed

- [mu-zi-lee/qwen3-tts-skill](https://github.com/mu-zi-lee/qwen3-tts-skill): a full local TTS workflow covering model variants, generation commands, and a separate dubbing-preparation Skill. The variant separation is useful. The dubbing guide contains a broad emotion-cue mapping, but it is not evidence that those cues control Base voice cloning; this project does not copy it as a Base-control recipe.
- [AGISeek/agent-skills — qwen3-tts-mlx](https://github.com/AGISeek/agent-skills/tree/main/skills/qwen3-tts-mlx): a local MLX generation Skill with model/CLI examples. It is execution-oriented, not a prompt-only adaptive interview.
- [jjs-js/qwen3-tts-voice-cloning-skill](https://github.com/jjs-js/qwen3-tts-voice-cloning-skill): focused on setup, reference audio, model selection, and cloning modes. Those concerns are outside this repo's prompt-writing scope.

## Initial prompt-only comparison

Three paired examples were run with and without the draft Skill:

1. **Clear documentary narration request:** both versions returned useful complete prompts; the Skill version more consistently paired the named voice with its reference audio/transcript and preserved the exact text.
2. **Ambiguous “make it more emotional” request:** the no-Skill version guessed a celebratory arc (relief/joy, gratitude, confidence). The Skill version asked one targeted question about the intended listener feeling. This was the clearest demonstrated improvement.
3. **Clear new-hire welcome request:** both answered directly without unnecessary questions; the Skill version added systematic voice-reference and verbatim-text checks.

This is a small qualitative prompt-output review, not a statistically robust benchmark. No generated audio was listened to. It supports the adaptive-interaction design, not claims about acoustic quality.

## Evaluation direction

Future tests should compare prompts on different speakers, scripts, and styles. To claim acoustic benefit, users must generate the actual audio with their Agent, compare results under the same reference audio and script, and report listening judgments. Keep observed examples labeled with their specific workflow and avoid turning one success into a universal template.
