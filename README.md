<div align="center">

# Autopilot: Zero to Hero

### Build AI agents that run on their own. Then find out why they can't stop.

A free course, a short book, and three research papers, all in one repo.

[**Watch the course**](https://www.youtube.com/playlist?list=PLSZTCcoNvltk3vLurx2nR2KK43HeXyuG_) ·
[**Read the book**](book/00-start-here.md) ·
[**Run the code**](#run-it-yourself) ·
[**See the papers**](#the-papers)

</div>

## ▶ The course, video by video

Six videos, about two and a half hours. Each one has a matching chapter in the book.

<table>
<tr>
  <td width="270"><a href="https://youtu.be/LgyVbuuXAiM"><img src="assets/thumbs/intro.jpg" width="260" alt="Intro. Start here"></a></td>
  <td><b>Intro. Start here</b> · 5 min<br>What the course covers, and what you need before you begin.<br><a href="https://youtu.be/LgyVbuuXAiM">▶ Watch</a> · <a href="book/00-start-here.md">📖 Read: Start here</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/8DXtpHkFpwo"><img src="assets/thumbs/part1.jpg" width="260" alt="Part 1. What is an autonomous loop?"></a></td>
  <td><b>Part 1. What is an autonomous loop?</b> · 9 min<br>A plain loop, an agentic loop, and an autonomous loop: what makes each one different, and what changes when no human is in the seat.<br><a href="https://youtu.be/8DXtpHkFpwo">▶ Watch</a> · <a href="book/01-what-is-a-loop.md">📖 Read: What is a loop?</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/Uc52Y8EE2Hk"><img src="assets/thumbs/part2.jpg" width="260" alt="Part 2. Build your first autonomous agent"></a></td>
  <td><b>Part 2. Build your first autonomous agent</b> · 21 min<br>Try, evaluate, improve, retry. The AI writes code, the code runs, the score goes back to the AI, and it tries again.<br><a href="https://youtu.be/Uc52Y8EE2Hk">▶ Watch</a> · <a href="book/02-build-your-first-loop.md">📖 Read: Build your first loop</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/Tz6HSeJ2U_g"><img src="assets/thumbs/part3.jpg" width="260" alt="Part 3. AI can't satisfy itself"></a></td>
  <td><b>Part 3. AI can't satisfy itself</b> · 20 min<br>The agent finds its best answer and keeps going anyway. Why that happens, and why a second agent is the way out.<br><a href="https://youtu.be/Tz6HSeJ2U_g">▶ Watch</a> · <a href="book/03-the-stopping-problem.md">📖 Read: The stopping problem</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/TTtIi-s8DRw"><img src="assets/thumbs/part4.jpg" width="260" alt="Part 4. Dual agents and the Omega gate"></a></td>
  <td><b>Part 4. Dual agents and the Omega gate</b> · 39 min<br>A coder writes the code. A reviewer watches the results and holds the STOP key. The Omega gate turns that decision into a number.<br><a href="https://youtu.be/TTtIi-s8DRw">▶ Watch</a> · <a href="book/04-fixing-it-with-teams.md">📖 Read: Fixing it with teams</a></td>
</tr>
<tr>
  <td width="270"><a href="https://youtu.be/awCtmxosoEU"><img src="assets/thumbs/part5.jpg" width="260" alt="Part 5. Fixing it with math"></a></td>
  <td><b>Part 5. Fixing it with math</b> · 55 min<br>AI can't stop itself, so make it prove its progress with mathematical prompting, in loops with two and three agents.<br><a href="https://youtu.be/awCtmxosoEU">▶ Watch</a> · <a href="book/05-fixing-it-with-math.md">📖 Read: Fixing it with math</a></td>
</tr>
</table>

After the videos, read [What's next](book/06-whats-next.md) for open questions and an experiment you can run yourself. The [glossary](book/glossary.md) explains every term in plain words.

**What you need:** basic Python. You don't need a paid API key, because the main experiments also run on free local models through [Ollama](https://ollama.com).

Prefer one page? The whole story is also a [single-page field guide](https://claude.ai/code/artifact/4413a456-27c6-4791-9a14-199675072d76).

## The idea

Ask a person to draw an apple and stop when they are happy with it. They draw it five or six times, and stop.

Ask an AI the same thing, and it often keeps drawing. It can pass its own best apple and never notice.

This course is about that gap. You build an AI loop from zero, watch it fail to stop, and then fix it in two different ways.

```mermaid
flowchart LR
    A[AI writes code] --> B[Code runs]
    B --> C[Score comes back]
    C --> D{Good enough?}
    D -- "keep going" --> A
    D -- "STOP" --> E[Done]
```

The hard part is the diamond. No human answers that question. The AI has to.

## What we found

**1. One agent, left alone, often does not know it is done.** Two agents got the same task:

| | Best score | What happened next |
|---|:---:|---|
| Qwen2.5-Coder 7B, local and free | 80.65% | Stopped by itself after 9 rounds |
| GPT-4o-mini, about $1 in API calls | 80.90%, at round 8 | Ran 28 more rounds, never said STOP, and was shut down at round 36 |

Nearly the same score. Only one of them knew it was finished. We call the other behaviour the **Autonomous Sunk-Cost Fallacy**.

**2. A second agent helps.** One AI writes the code. Another only reviews the results and decides when to stop. On table data:

| | Accuracy | Time | Sunk-cost episodes per run |
|---|:---:|:---:|:---:|
| Best single agent | 94.92% | 3,432 s | 8.7 |
| Best two-agent team | 93.73% | 330 s | 0 |

About 1 point less accuracy, for about a tenth of the time.

**3. Math helps too.** Give the reviewer a number instead of a feeling. Omega (Ω) scores the last five valid attempts on quality, progress, and waste, then the reviewer picks: continue, stop, pivot, or escalate. With it, 35 of 36 runs stopped on the reviewer's decision.

### Where it does not work

- **The team lost on text data.** It scored 81.16%, against 89.88% for the best single model. Text often needs several flat rounds before a jump, and the reviewer stops too early.
- **Not every model has the problem.** Newer code-tuned models, such as Qwen2.5-Coder, usually stop properly by themselves.
- **The best team depends on the data.** One of the least efficient pairs on tables was the top performer on images. Paper 3 calls this the Modality Paradox.
- **The wide model comparison in Paper 2 is exploratory.** Much of it is one run per model, so treat the ranking as a hint, not a final answer.

## Run it yourself

> [!WARNING]
> These loops run code written by an AI, directly on your machine. There is a time limit, but **no real sandbox**. Use a virtual machine, a container, or a computer with nothing important on it.

**Free, with a local model.** Install [Ollama](https://ollama.com), then:

```bash
git clone https://github.com/m4vic/Autopilot-zero-to-hero.git
cd Autopilot-zero-to-hero/aeos_sunk_cost
pip install -r requirements.txt

ollama pull qwen2.5-coder:7b
python runner.py --backend ollama --model qwen2.5-coder:7b
```

In this normal mode, the script stops an agent that gets 15 rounds with no improvement. To see whether the AI can stop by itself, add `--boundless`.

**Two agents, a reviewer and a coder:**

```bash
ollama pull qwen2.5-coder:14b
ollama pull deepseek-coder-v2:16b
python runner_critic.py --reviewer ollama/qwen2.5-coder:14b --coder ollama/deepseek-coder-v2:16b --dataset tabular
```

This is the best pair from the table above. Both are large models, so pick smaller ones if your GPU struggles.

**With a paid API.** Set `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or `GEMINI_API_KEY`, then change the backend and model:

```bash
python runner.py --backend openai --model gpt-4o-mini
```

Watch your spending. A run can go on for many rounds. You can press Ctrl+C at any time.

| Option | What it does |
|---|---|
| `--dataset tabular`, `text` or `vision` | Choose the kind of data |
| `--samples 10000` | How many samples to use |
| `--boundless` | The real stopping test (`runner.py` only). Nothing pushes or stops a stuck agent until round 100 |

The first, simplest loop from Paper 1 is in [`experiments/aitl_blind_nas/`](experiments/aitl_blind_nas/). It uses OpenAI by default; its README covers the setup.

## The papers

| | Paper | Question |
|:---:|---|---|
| 1 | [AI In The Loop: a taxonomy](https://zenodo.org/records/21535728) | What is an AI loop with no human in it? |
| 2 | [The Autonomous Sunk-Cost Fallacy](https://zenodo.org/records/21535645) | Do agents know when to stop? Tested on 13 models. |
| 3 | [The Modality Paradox](https://zenodo.org/records/21534310) | Does a second agent fix it? Tested over 132 runs, plus 36 for the math version. |

These are preprints on Zenodo. To cite them, use [`CITATION.cff`](CITATION.cff) or the "Cite this repository" button on GitHub.

## What is in this repo

| Folder | What is inside |
|---|---|
| [`book/`](book/) | The course in writing, in plain language |
| [`aeos_sunk_cost/`](aeos_sunk_cost/) | Code for Papers 2 and 3: one agent, two agents, long runs |
| [`experiments/`](experiments/) | The first loop from Paper 1, and the design of the Paper 3 experiment |
| [`docs/`](docs/) | Formal definitions and design principles |
| [`paper/`](paper/) | Paper sources, PDFs, and figures |

## More from Neuralchemy

This course is about agents that can't stop. The next one is about agents that can be attacked: [**Hands-On AI Security**](https://github.com/m4vic/Hands-On-Ai-Security).

Made by [Sanskar Jajoo](https://github.com/m4vic). Code under the [MIT License](LICENSE). If the course helped you, a star helps other people find it.
