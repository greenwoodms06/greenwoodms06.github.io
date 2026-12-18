---
title: 'Prompts cheat sheet: where the good prompts, agent loops and test tasks are shared'
description: 'Official prompting guides, the showcase prompts people throw at every new model, how long unattended runs are set up, prompt collections worth copying from, and public task sets for testing a model or your own setup. What each source is good for, and what is mostly noise.'
pubDate: 2026-12-18
tags: [ai, llm, claude-code, how-to]
draft: false
relatedProjects: []
authorship: ai
kind: how-to
---

Every time a new model comes out, my feed fills with people throwing prompts at it: draw this, build that game, make this movie, run for six hours and show me what you got. I wanted to see the actual prompts, and to know which sources are worth reading and which are noise.

This is the list I wanted. It's a snapshot from 18 December 2026 and I won't keep it updated. Each source was opened on its own page that day. The "Good for" column says why I'd go there:

- **Learn:** how to write a prompt for a given model.
- **Ideas:** real prompts and what came out of them.
- **Copy:** ready-made prompts and patterns.
- **Test:** tasks with a checkable answer, for trying out a new model or your own setup.

## The short version

| I want… | Start here |
|---|---|
| To write better prompts for one model | The lab's own guide: [Anthropic](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices), [OpenAI](https://platform.openai.com/docs/guides/prompt-engineering), [Google](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| To see the prompts behind the viral demos | [Simon Willison's pelicans](https://simonwillison.net/tags/pelican-riding-a-bicycle/), [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) |
| An agent that works for hours without me | Anthropic's [long-running harness posts](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Claude Code's [`/goal`](https://code.claude.com/docs/en/goal), [the Ralph loop](https://ghuntley.com/ralph/) |
| Patterns for agents, loops and swarms | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [awesome-agentic-patterns](https://github.com/nibzard/awesome-agentic-patterns), [loop-engineering](https://github.com/cobusgreyling/loop-engineering) |
| Prompts to copy | [prompts.chat](https://prompts.chat/), [Fabric](https://github.com/danielmiessler/Fabric) |
| Tasks to test a model or my own setup | [Terminal-Bench](https://www.tbench.ai/), [SWE-bench](https://www.swebench.com/), [GDPval's public tasks](https://huggingface.co/datasets/openai/gdpval), [Vending-Bench](https://andonlabs.com/evals/vending-bench) |

## By field

Where people share prompts for each kind of work. The big collections sort by everyday jobs (coding, writing, marketing), not by field, so this is the index they don't have. "How much" is my read of what's out there, not a count.

| Field | Where its prompts live | How much |
|---|---|---|
| Film and video | [Seedance prompts](https://github.com/ZeroLu/awesome-seedance) and similar libraries for each video model; [prompts.chat's video category](https://prompts.chat/categories); [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) for animations written as code | Lots, tied to one model each |
| Images and design | [prompts.chat's image category](https://prompts.chat/categories) (900+); per-model galleries like [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | Lots, tied to one model each |
| 3D: Blender, CAD, game assets | Shared as skills, not prompts: see my [3D assets cheat sheet](/blog/3d-assets-cheat-sheet/) | Mostly skills |
| Game engines (Unreal, Unity, Godot) | [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills); the Game Development section of [awesome-prompts](https://github.com/ai-boost/awesome-prompts) | Mostly skills |
| Code and software | Everything above: [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code), [prompts.chat's coding category](https://prompts.chat/categories), the long-run harness posts | Lots |
| Engineering, science, system modelling | The Industrial section of [awesome-prompts](https://github.com/ai-boost/awesome-prompts); small projects like [MATLAB agent skills](https://github.com/wzyn20051216/matlab-agent-skills) and [omagent](https://github.com/MasoudMiM/omagent) for OpenModelica | Few |
| Writing and research | [Fabric](https://github.com/danielmiessler/Fabric), [prompts.chat's writing category](https://prompts.chat/categories), the research section of [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Lots |

## What's noise

Search "best prompts 2026" and most of what comes back is listicles: dozens of "copy-paste templates" with no result shown and no sign anyone ran them. Skip anything that shows a prompt without its output.

The more useful warning comes from Geoffrey Huntley, who runs a coding agent in a loop for weeks. Asked for his prompt, he answered that [there is no perfect prompt](https://ghuntley.com/ralph/): his evolved by watching the agent fail and tuning, and you won't get his results by copying it. Read shared prompts for their structure and the reasoning behind them, not as magic words.

## Learn: the labs' own guides

The labs know their own models best, and they rewrite these guides when a model changes.

<details>
<summary>Show the table (6 rows)</summary>

| Source | What's in it | Good for |
|---|---|---|
| [Anthropic: prompting best practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices) | How current Claude models read instructions, with examples. Start from the [overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview). | Learn |
| [Anthropic: Claude Code best practices](https://code.claude.com/docs/en/best-practices) | How to brief a coding agent, set it up and keep it on track | Learn |
| [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | The basic shapes: chains, routing, parallel workers, an orchestrator with helpers, a generator with an evaluator. Read this before any swarm. | Learn |
| [OpenAI: prompt engineering](https://platform.openai.com/docs/guides/prompt-engineering) | OpenAI's main guide. Their [Cookbook](https://cookbook.openai.com/) holds model-specific ones, like the [GPT-5 prompting guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide) (now marked archived). | Learn |
| [Google: prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) | Gemini's guide | Learn |
| [Anthropic's published system prompts](https://platform.claude.com/docs/en/release-notes/system-prompts) | The real instructions behind claude.ai and the Claude apps. A long, working example of how a lab briefs its own model. | Learn, Ideas |

</details>

## Ideas: showcase prompts

These are the "throw it at the new model" prompts.

<details>
<summary>Show the table (4 rows)</summary>

| Source | What's in it | Good for |
|---|---|---|
| [Simon Willison: pelican riding a bicycle](https://simonwillison.net/tags/pelican-riding-a-bicycle/) | One prompt, "Generate an SVG of a pelican riding a bicycle", run on nearly every model release since 2024: 164 posts so far, each with the picture. The outputs are also [on GitHub](https://github.com/simonw/pelican-bicycle). A single fixed prompt makes models easy to compare. | Ideas, Test |
| [Simon Willison's blog](https://simonwillison.net/) | Beyond pelicans: he writes up most new model releases, with the prompts he used | Ideas |
| [awesome-gpt-6.3-astra-blender](https://github.com/JackChen-me/awesome-gpt-6.3-astra-blender) | 309 Blender and 3D films made with GPT-6.3 Astra, 79 of them with the creator's prompt. Many are long unattended runs. | Ideas |
| [awesome-opus5-5-videos](https://github.com/yihui-dev/awesome-opus5-5-videos) | 703 prompts behind viral videos made with Claude Opus 5.5, each written as code (HTML, Canvas, SVG, Three.js) and linked to the creator's post | Ideas |

</details>

Image and video models have their own huge prompt galleries on GitHub, one per model. They are mostly style recipes and go out of date with each release.

## Long unattended runs: loops and harnesses

The "set it going and come back in a day" prompts are rarely one prompt. They are a short prompt inside a loop that keeps restarting the agent, plus files it leaves for its next session. The loop and the files are called the harness.

<details>
<summary>Show the table (7 rows)</summary>

| Source | What's in it | Good for |
|---|---|---|
| [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | A first agent sets up the project, a feature list and a progress file; each later session makes progress on one feature, logs it and commits | Learn |
| [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) | The follow-up: multi-hour builds, and turning "is this design good?" into something an evaluator can grade | Learn |
| [Long-running agent example repo](https://github.com/anthropics/cwc-long-running-agents) | Three working ingredients: every check starts as failed until evidence is opened, a separate reviewer that never saw the build, and notes the agent writes for its next session. A conference take-home, not maintained. | Copy |
| [Claude Code `/goal`](https://code.claude.com/docs/en/goal) | Built-in version: set a finish condition and Claude keeps working until a separate model agrees it's met | Copy |
| [The Ralph loop](https://ghuntley.com/ralph/) | The simplest harness: the same prompt fed to an agent in a `while` loop. Read for its honest notes on how the prompt evolved. | Ideas |
| [Addy Osmani: Long-running agents](https://addyosmani.com/blog/long-running-agents/) | An April 2026 overview of how the labs and practitioners do it, Ralph included | Learn |
| [Casa de Llum (Sagrada Família)](https://github.com/krishnerkar/sagrada-familia) | The full output of a reported 20-hour, one-prompt run: a catalogue of 132 historical and modern references, a 2022 LiDAR survey, one Blender Python script per shot, camera records and render logs. The prompt was a single sentence; the repo shows what the agent built around it. | Ideas |

</details>

## Copy: collections and pattern catalogues

<details>
<summary>Show the table (7 rows)</summary>

| Source | What's in it | Good for |
|---|---|---|
| [prompts.chat](https://prompts.chat/) | The biggest community prompt library (it began as "Awesome ChatGPT Prompts"). Prompts are CC0. Quality varies a lot. | Copy |
| [Fabric](https://github.com/danielmiessler/Fabric) | An open-source tool that organises prompts ("patterns") by real-world task, such as summarising a paper; the set is crowdsourced | Copy |
| [Prompt Engineering Guide](https://www.promptingguide.ai/) | Techniques explained with examples and papers, from basic prompting to agents | Learn |
| [awesome-agentic-patterns](https://github.com/nibzard/awesome-agentic-patterns) | Agent patterns that more than one team uses, each backed by a public reference | Learn, Copy |
| [loop-engineering](https://github.com/cobusgreyling/loop-engineering) | Patterns and starter kits for loops that find work, hand it to agents and check the result | Copy |
| [awesome-prompts](https://github.com/ai-boost/awesome-prompts) | Curated prompts, frameworks and papers with an engineering bias, harnesses and red teaming included | Learn, Copy |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Hand-picked resources for Claude Code | Copy |

</details>

There are also popular collections of other AI tools' hidden system prompts, like [this one](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools). They show how big products structure their instructions, but they were extracted by users and nobody can confirm they're current or complete.

## Test: public tasks with a checkable answer

For testing a new model, or the same model with and without your own setup, you want tasks whose result can be checked by something other than your eye.

<details>
<summary>Show the table (6 rows)</summary>

| Source | What's in it | Good for |
|---|---|---|
| [Terminal-Bench](https://www.tbench.ai/) | Hard tasks done in a terminal, each with an automatic check. The tasks are browsable on the site. | Test |
| [SWE-bench](https://www.swebench.com/) | Real GitHub issues from Python projects, checked by their tests. "Verified" is 500 issues filtered by people; "Lite" is 300 for a cheaper run. | Test |
| [GDPval](https://huggingface.co/datasets/openai/gdpval) | 220 public tasks from 44 occupations (from [OpenAI's GDPval](https://openai.com/index/gdpval/)), each a text prompt plus reference files. Good for non-coding work, but graded by rubric, not by a script. | Test, Ideas |
| [Vending-Bench 2](https://andonlabs.com/evals/vending-bench) | An agent runs a simulated vending business for a long stretch; the score is money made and how many days before it stops selling. A test of staying coherent, not of cleverness. | Ideas |
| [METR time horizons](https://github.com/METR/eval-analysis-public) | How long a task (in human time) an agent can finish. The analysis code and data are public; their finding is that this length has doubled about every 7 months. | Ideas |
| [FrontierSWE](https://github.com/Proximal-Labs/frontier-swe) | Very long coding and ML-research tasks, collected with academic and industry partners | Test |

</details>

**If you build your own test:** pick tasks that end in something a script can check (the tests pass, the file exists, the number is right), run each one more than once, and run the same task with and without your setup. Benchmarks ask that their tasks stay out of training data; Terminal-Bench prints that request on its front page. Keep your own task set out of public repos for the same reason.
