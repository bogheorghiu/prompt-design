# Prompt Design

A single skill, `prompt-design`, for designing, revising, evaluating and debugging prompt
artifacts for any model: system prompts and personas, agent and subagent definitions, skills and
their routing descriptions, rule files, tool and output contracts, few-shot banks, graders and
rubrics, and one-shot requests.

## What it is built to do differently

Most prompt-rewriting skills take a draft and return a better draft. This one treats a prompt as an
artifact with a deployment. The points below describe its instructions; what testing actually
measured is under Evidence.

- **It asks for what changes the answer.** If the target model, how the prompt is delivered (one
  chat turn, a standing system prompt, an agent in a loop), or the objective is missing, it looks
  in the files it can reach, then goes by what a wrong guess would change: a detail becomes a stated
  assumption, a few lines come as a draft with the question, and a gap that would change the whole
  prompt is asked about first. When no person is there to answer, it proceeds on the most defensible
  reading and logs every assumption.
- **It repairs from the actual failure.** Paste the prompt and the outputs that went wrong; it
  fixes what in the prompt caused them, so that similar cases are fixed too. If the structure is
  the problem, it says so and proposes a rewrite.
- **It keeps what other things depend on** (placeholders, field names, enum strings, paths,
  numbers) and reports each change with its reason.
- **It is told not to invent facts** about models, tools or limits. What the design rests on is to
  be checked or marked as assumed.

Invoke it as `/prompt-design:prompt-design <your request>`, or let Claude pick it up when you
ask for help with a prompt.

## Install

In Claude Code, this repository is also a plugin marketplace:

```
/plugin marketplace add bogheorghiu/prompt-design
/plugin install prompt-design@prompt-design
```

For a quick polish of a one-off chat prompt, a plain rewriting skill is faster (about a third of the
time in the October test); this one is built for prompts that run many times, run unattended, or are
consumed by code.

## Example requests

1. "This classifier prompt for gpt-5-mini keeps returning extra keys and breaks our JSON parser.
   Here is the prompt and three outputs that failed: …"
2. "Write the system prompt for a support agent that runs on Claude Sonnet with read access to our
   docs; it must never promise refunds."
3. "Our skill's description isn't being picked for requests like these five, but is for these two
   it shouldn't catch. Rewrite the description."

## What it runs and sends

It ships no scripts, hooks or MCP servers. It is instructions only, but two of them can lead Claude
to act:

- It checks facts the design rests on, so when your session has web search, web fetch, subagents or
  other models available, Claude may use them for that without being asked, and what it sends can
  include details of the prompt you are working on. Otherwise it marks the fact as assumed.
- It tries a new prompt on a few inputs before handing it over, if it can, with a stand-in for
  anything that sends, deletes or spends.

If you don't want that, say so in your request.

## Evidence

### Version 0.3.0, tested on 2026-12-23

Two Claude models answered 28 requests that left out a fact the prompt depended on, and 20 clear
requests, with no skill, with 0.1.6, with 0.3.0, and with a variant of 0.3.0 that keeps parts in
extra files: 304 runs. The decision rules were fixed before the runs. Two judge models, one of them
from another company, scored each reply against a checklist.

| | Items met, something missing | Items met, clear requests |
|---|---|---|
| No skill | 70% | 98% |
| 0.1.6 | 82% | 98% |
| **0.3.0** | **84%** | **98%** |
| 0.3.0 with extra files | 75% | 99% |

- **When something is missing, it helps:** 14 points above no skill (95% interval 7 to 20).
- **It is about as good as 0.1.6 at less than half the length.** The difference is 1 point (-5 to
  +8).
- **It helps by asking.** It asked about a missing fact in 35 of 56 runs, against 8 of 56 without
  a skill. The scripted person in the test gave a fact only when asked. A real person might also
  correct a wrong assumption, so expect a smaller gain in normal use.
- **On clear requests there was nothing to gain,** and no version did harm that the test could see.
- **It takes longer:** 74 seconds against 50 when something is missing, 54 against 41 otherwise.

Limits: the same two Claude models wrote the requests and checklists, and each combination ran once.
The judges didn't know that versions were being compared, but most 0.3.0 replies carry a label
(`[ASSUMPTION]`) that only the skill uses.

### Versions 0.1.x, tested on 2026-10-01

Tested under its earlier name, `prompt-engineering` (0.1.6 has the same instructions plus a rule on
who may start a skill, command or agent, which these results don't cover),
against four other prompt skills in Anthropic's Directory and against no skill: 31 test cases (27
written without knowledge of which skills were under test, 4 from another skill's own eval suite),
Claude Opus 5 running every arm, decision rules fixed before the runs.

- On held-out cases its checklist pass rate was 0.883 against 0.801 for the same model with no
  skill (0.855 if one run that only asked questions and delivered nothing is scored as failing).
- None of the other prompt skills was ahead of it by the pre-set margin of 0.05, and it was not
  clearly ahead of them either: prompt-brain scored 0.883 to its 0.857 in the first round, and
  0.834 to its 0.883 on held-out cases.
- Its clearest lead was on requests missing a requirement that changes the answer — three cases in
  all, so read it as a tendency.
- In the first round it did worse than no skill on writing skills and their descriptions (0.78
  against 0.96) and was the lowest of all arms on graders (0.75). It took about 1.5 times as long
  as no skill.
- Replies were scored against per-case checklists by two judge models: Claude and GPT in the first
  round, two Claude models with a Gemini spot check on held-out cases.

The test records are not public yet.

## Worked examples

Both were written for earlier, longer versions, and the skill doesn't load them:
[recasting a support agent's prompt](docs/example-support-agent-recast.md) and
[a case study of one real session](docs/case-study-charter-port.md).

## Support

Questions and bug reports: open an issue on this repository.

## License

MIT — see `LICENSE`.

Written by Bogdan Gheorghiu with Claude (Anthropic). The skill adapts ideas from
`intrinsic-prompt-design` (github.com/bogheorghiu/ex-cog-dev, MIT, same author): giving reasons
where judgment is needed, repairing from the actual failure, and sorting a challenge before
answering it.
