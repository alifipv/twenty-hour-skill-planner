# Twenty-Hour Skill Planner

**Turn "I want to learn X" into a 20-hour practice plan that ends with something you can actually do.**

![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Method: The First 20 Hours](https://img.shields.io/badge/Method-The%20First%2020%20Hours-blue)

A Claude skill for planning the first 20 focused hours of any practical skill, based on the four-step method in Josh Kaufman's *The First 20 Hours*.

Most study plans answer "What should I read?" This one answers a better question: **what should I practice, in what order, and how will I know it's working?** It turns a vague goal into one narrow, observable target, the few subskills that matter most, and a schedule built around deliberate practice and fast feedback.

For example, "I want to learn data analysis" might become:

> **After 20 hours, I can clean a raw survey dataset, produce three charts, and deliver a five-minute summary with two evidence-based conclusions.**

## What you get

- **A target you can test** — one sentence describing what you will be able to do, under what conditions, to what standard.
- **A ranked subskill map** — the critical few subskills to drill now, and everything else parked under "Later."
- **An hour-by-hour practice plan** — every block includes a goal, task, time estimate, feedback method, and a "done when" test.
- **A short resource list** — at most three resources, chosen to help you self-correct rather than replace practice. When web search is available, they are checked for existence and freshness.
- **Feedback you can act on** — answer keys, rubrics, tests, recordings, running code, or a mentor, depending on the skill.
- **Barriers and a schedule** — the friction most likely to derail you, a fix for each, and a default cadence of 40 minutes a day for about 30 days.
- **Checkpoints that adjust the plan** — at hours 2, 8, 14, and 20, weak spots get more time and new subskills wait.
- **An honest reality check** — 20 hours is a path to functional performance at a narrow target, not mastery. If your goal needs more time, the skill says so and maps the first block plus what comes later.

## Installation

### Claude Code

Install the skill in your personal skills directory. Run these commands from the folder containing `SKILL.md`.

**macOS / Linux**

```bash
mkdir -p ~/.claude/skills/twenty-hour-skill-planner
cp SKILL.md ~/.claude/skills/twenty-hour-skill-planner/SKILL.md
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\twenty-hour-skill-planner" | Out-Null
Copy-Item .\SKILL.md "$HOME\.claude\skills\twenty-hour-skill-planner\SKILL.md"
```

To share the skill with everyone working in one repository, install it at the project level instead:

```bash
mkdir -p .claude/skills/twenty-hour-skill-planner
cp SKILL.md .claude/skills/twenty-hour-skill-planner/SKILL.md
```

On Windows, create `.claude\skills\twenty-hour-skill-planner` and copy `SKILL.md` into it. Commit `.claude/skills/` if you want the rest of the team to get it.

### Claude.ai and Claude Desktop

Custom skills require a plan and workspace where skills are enabled.

1. Zip the skill folder from its parent directory, keeping `twenty-hour-skill-planner/` at the top level of the archive:

   ```bash
   zip -r twenty-hour-skill-planner.zip twenty-hour-skill-planner/
   ```

   On Windows, right-click the `twenty-hour-skill-planner` folder and choose **Compress to ZIP file**.

2. In Claude, open **Customize → Skills** (older builds may show **Settings → Capabilities → Skills**) and choose **Add → Upload skill**. If your client shows a **Plugins** page instead, use **Upload plugin** there.
3. Select the ZIP file, upload it, and make sure the skill is switched on.
4. Start a new chat and describe a skill you want to learn.

Some clients also accept `SKILL.md` directly as a single-file upload.

### Check that it works

In Claude Code, run:

```text
/twenty-hour-skill-planner I want to learn to play one song on guitar. I'm a complete beginner and can practice 30 minutes a day.
```

In Claude.ai or Claude Desktop, start a new chat with:

```text
Use the twenty-hour-skill-planner skill to plan my first 20 hours learning public speaking. I need to deliver a 10-minute talk at work in six weeks.
```

If Claude Code doesn't pick up a newly installed personal skill, restart the session.

## Usage

### Start with a real goal

The more context you give, the fewer questions Claude has to ask:

```text
I want to learn data analysis so I can analyze customer survey data at work.
I'm starting from zero. I can practice 45 minutes a day and I have Excel and Python.
```

With the skill enabled, Claude loads it automatically when your request matches its description. It will only ask for missing details that change the plan, and it will state its assumptions if you don't answer.

You get back:

1. The target sentence
2. A reality check on what 20 hours can and cannot deliver
3. A subskill map
4. The hour-by-hour plan
5. Resources, tools, barriers, and fixes
6. A progress tracker with checkpoints at hours 2, 8, 14, and 20

### Adjust the plan at a checkpoint

The plan is meant to change once real practice starts. Bring back evidence:

```text
I finished hours 0–8. Here are my timed drill results and the mistakes I keep making.
What should change in hours 8–14?
```

The skill moves time toward the weakest critical subskill and holds off on new subskills until the core ones pass their tests.

### Ask for a learning module

When a subskill needs teaching, not just practice:

```text
Turn the first subskill in my plan into a learning module I can work through tonight.
```

Each module teaches in this order: first principles, a plain-words explanation, an analogy and worked example, practice, then Cornell notes (cue questions, notes, summary). Claude creates a file only when you ask for one or when the module is meant to be kept.

## How it works

The skill follows Kaufman's four steps:

1. **Set the target.** Define one observable performance and pick a project you actually care about.
2. **Deconstruct.** Work backward from the finished performance, rank subskills by how often the target uses them, and keep only the critical few for the first 20 hours.
3. **Learn enough to self-correct.** Choose at most three resources and add a checklist or answer key so you can spot your own mistakes.
4. **Remove barriers and schedule.** Name the distractions and setup friction, fix them, and commit to the full 20 hours before starting.

It also checks whether the request is a skill at all: the learner must end up able to **perform** something, not just know something. Requests for ordinary subject modules, worksheets, quizzes, or one-off explanations are out of scope.

### The 20-hour map

The default structure adapts to the skill:

| Hours | Phase | What you produce |
|---|---|---|
| 0 (prep, not counted) | Deconstruct and set up | Subskill list, tools ready |
| 0–2 | Baseline attempt at the real task | Recorded mistakes |
| 2–8 | Drill the top subskills, one at a time | Timed drills |
| 8–14 | Combine subskills in small tasks | 2–3 mini projects |
| 14–18 | Full target performance with feedback | Draft final project |
| 18–20 | Timed test without help | Score against the target |

### When it triggers, and when it doesn't

| Request | What happens |
|---|---|
| "I want to learn public speaking" | Plans toward delivering a specific talk with clear structure and controlled pacing |
| "Help me prepare for physics olympiad specialization" | Plans a functional first 20-hour block and shows what later blocks need |
| "I want to hold a basic conversation in Spanish on my trip" | Targets the conversations you actually need, not general fluency |
| "Explain regression" | Not triggered: that's an explanation, not a performance goal |
| "Make a quiz on cell biology" | Not triggered: that's a knowledge check, not a skill plan |
| "Build a Grade 9 module on geography" | Not triggered: that's an ordinary subject module |

## Make it yours

The defaults live in `SKILL.md`. Adjust the schedule (currently 40 minutes a day for about 30 days), the hour-by-hour map, or the output format to fit how you learn. If you change the frontmatter `description`, keep the trigger conditions and the "do not use for" clause intact so Claude still loads the skill at the right time.

## License and credits

Released under the MIT License.

The method is based on Josh Kaufman's *The First 20 Hours: How to Learn Anything... Fast*. This project is not affiliated with or endorsed by the author. Twenty hours is a practical heuristic, not a scientific law or a guarantee of results.
