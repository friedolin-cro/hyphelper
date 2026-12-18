# HypHelper for ChatGPT or Gemini

HypHelper is built as a Claude plugin, but you can run the same coach in ChatGPT or Gemini by making your own custom assistant from these files. It takes about five minutes.

## 1. Get the files

Download [`hyphelper-chatgpt-gemini.zip`](https://github.com/friedolin-cro/hyphelper/releases/latest/download/hyphelper-chatgpt-gemini.zip) and unzip it. You get:

- `instructions.md`: the behaviour, to paste in.
- `knowledge/`: three reference files to upload (`hypothesis-kit-v4.md`, `Good-hypothesis.txt`, `Hypothesis-creation.txt`).

## 2a. ChatGPT (custom GPT)

Building a GPT needs a paid ChatGPT plan. Using one that someone shares with you does not.

1. In ChatGPT, open **GPTs** > **Create**, then the **Configure** tab.
2. **Name:** HypHelper, Hypothesis Writer
3. **Description:** A strict, step-by-step coach for writing online experimentation hypotheses using Craig Sullivan's Hypothesis Kit V4. It never writes the hypothesis for you.
4. **Instructions:** paste the whole of `instructions.md`.
5. **Conversation starters:**
   - Help me develop a hypothesis for an experiment.
   - I have an idea for a test. Help me clarify the change and expected impact.
   - I'm struggling to distinguish the behavioural impact from the metric.
   - Help me identify the evidence behind my hypothesis.
6. **Knowledge:** upload the three files from `knowledge/`.
7. **Capabilities:** web search and image generation can stay off.
8. Click **Create**. Choose "Only me", "Anyone with the link" or your workspace to share it.

## 2b. Gemini (Gem)

1. In Gemini, open **Explore Gems** > **New Gem**.
2. **Name:** HypHelper, Hypothesis Writer
3. **Instructions:** paste the whole of `instructions.md`.
4. **Knowledge:** add the three files from `knowledge/`.
5. Click **Save**. Use the share button on the Gem to give others a link.

## 3. Check it works

Start a new chat and say "Help me develop a hypothesis for an experiment". It should show the hypothesis template first and ask if you have questions. If it jumps straight into writing a hypothesis for you, check the whole instructions file was pasted.

## Credits

Hypothesis format: Craig Sullivan, [Hypothesis Kit V4](https://optimiseordie.medium.com/hypothesis-kit-v4-4a1441f77ddc). Credit also to Johann van Tonder.
