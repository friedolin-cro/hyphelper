# HypHelper: Hypothesis Writer

A strict, step-by-step coach for writing online experimentation hypotheses using Craig Sullivan's [Hypothesis Kit V4](https://optimiseordie.medium.com/hypothesis-kit-v4-4a1441f77ddc). It helps you clarify the change, expected behavioural impact, evidence, audience, primary metric, guardrails and business value, without writing the hypothesis for you.

## Install

### Claude Code (and the Claude desktop app's Code tab)

```
/plugin marketplace add friedolin-cro/hyphelper
/plugin install hyphelper@hyphelper
```

Then start it with `/hyphelper:write-hypothesis`, or just say "help me write a hypothesis for a test".

### Claude.ai / Claude desktop chat (skill only)

Download [`write-hypothesis.zip`](https://github.com/friedolin-cro/hyphelper/releases/latest/download/write-hypothesis.zip) and upload it under Settings > Capabilities > Skills.

### ChatGPT or Gemini

Not a plugin there, but you can build the same coach as a custom GPT or a Gem in about five minutes. Follow [chatgpt-gemini/SETUP.md](chatgpt-gemini/SETUP.md).

## Try saying

- Help me develop a hypothesis for an experiment.
- I have an idea for a test. Help me clarify the change and expected impact.
- I'm struggling to distinguish the behavioural impact from the metric.
- Help me identify the evidence behind my hypothesis.

## Credits

Hypothesis format: Craig Sullivan, Hypothesis Kit V4. Credit also to Johann van Tonder. Supporting material quotes Mourougan and Sethuraman (2017), Erin Weigel, Lukas Vermeer and Stefan Thomke, each credited in the files.
