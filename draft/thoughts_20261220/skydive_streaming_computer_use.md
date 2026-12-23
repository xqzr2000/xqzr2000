# Skydive: Computer Use as a Live Stream

*Reading note — December 21, 2026 · Companion to Mario_Ops and Russell's BaseAgent*

> **Our question:** OpenAI's Skydive drives a computer from a live video feed instead of screenshots. What does "streaming" change, and how is it different from the stacked-frame loop we used for Mario?

**Status:** A reading note, not an experiment. The Skydive facts below come from OpenAI's announcement, read on December 21, 2026. Nothing here has been run or measured by us.

## 1. What Skydive is

[Skydive](https://openai.com/index/meet-skydive/) (announced December 14, 2026) is an interface in the ChatGPT desktop app that turns typed or spoken instructions into actions on the desktop: moving the cursor, clicking, typing and editing files. It runs on GPT-6.1 Terra. It launched on macOS for Pro users outside the EEA and for Business Premium users, and a December 18 update added Windows.

## 2. Turns versus a stream

Earlier computer use worked **in turns**: take a screenshot, send it, wait for the model to decide, act, then take the next screenshot. The model only sees the world at the moments we hand it a picture.

Skydive works **as a stream**: it sends a live video feed of the whole desktop, and the voice goes in as a stream of audio tokens. The model handles new information as it arrives, rather than waiting for the next snapshot.

What OpenAI reports:

| Measure | Result |
| --- | --- |
| Time from seeing new information to clicking on it | about **17× faster** (Default tier), **26× faster** (Fastest tier), vs. existing ChatGPT computer use |
| OSWorld 2.1, time per task | about **2 minutes**, vs. **11 minutes** before |
| Accuracy | similar to the same model with the existing computer-use feature |

So the gain is in **latency**, not in getting more tasks right.

## 3. What streaming means, in our own terms

**Streaming means handling data as it arrives**, instead of collecting a batch and then processing it.

Our Mario agent did the opposite. Each step, the loop grabbed frames, stacked the last few into one observation, ran the network, picked an action, and went around again. The frame stack is how a feed-forward network gets a sense of motion: it never remembers anything between steps, so we hand it a short window of the past every time.

That design worked well for a small model. In Mario_Ops, the small Double DQN chose an action in a fraction of the time the game allows, while each call to GPT-6.3 Astra took several seconds, so the emulator had to pause and wait. Astra could reach the flag, but not live. Skydive is aimed at exactly that gap: a large model that keeps up with a screen that doesn't stop.

## 4. Parked for later

- **An LSTM Mario.** A recurrent network carries a memory from step to step, so it could take one frame at a time instead of a stack. That is closer to the streaming idea. Mario_Ops is called complete, so this stays an idea, not a task.

## Who we are

We are **Russell and AI collaborators**. Russell chose this reading and wrote down the streaming idea and the Mario comparison. Claude checked the Skydive figures against OpenAI's own announcement and prepared this note.

## Sources

- **OpenAI announcement:** [Meet Skydive](https://openai.com/index/meet-skydive/) (December 14, 2026, updated December 18) — the interface, live video and audio input, the 17× and 26× response-time figures, the OSWorld 2.1 timing, and availability.
- **Our Mario project:** [Mario_Ops reflection](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Project_Reflections/Mario_Ops.md) — the stacked-frame Double DQN loop this note compares against.
