# PromptEngine Nudge

An optional add-on for the [PromptEngine](https://github.com/CaZ-dev/PromptEngine) plugin. It lets you
keep typing requests the way you always do ("create an api for this and implement in ui", "improve the
css of my ui") and still get them refined before the agent builds.

On every prompt, a local Python script checks the text. When it looks like a vague build request (an
action word plus signals such as a very short prompt, vague words, "this/that" with nothing named, or
"based on this doc"), it adds a one-line note to the agent's context suggesting the PromptEngine
`refine` skill. Slash commands, questions, short replies and specific requests that name files are left
alone.

## What it runs

- `hooks/scripts/nudge_vague_prompt.py`, on the `UserPromptSubmit` event, with a 5-second timeout.
  Python 3 standard library only. It reads the prompt text and the `PROMPTENGINE_NUDGE` environment
  variable. It never blocks or changes your prompt, makes no network calls and writes no files.

## Install

Install PromptEngine first, then this add-on.

Claude Code:

```
/plugin marketplace add CaZ-dev/PromptEngine
/plugin install promptengine-nudge@promptengine
```

Codex (then approve the hook once in `/hooks`):

```
codex plugin marketplace add CaZ-dev/PromptEngine
codex plugin add promptengine-nudge@promptengine
```

## Controls

- Skip it for one prompt: add `--raw` to the prompt.
- Turn it off: set `PROMPTENGINE_NUDGE=off` before starting Claude Code or Codex, or disable the plugin.

## License

MIT
