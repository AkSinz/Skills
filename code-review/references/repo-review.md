# Repo review

A whole repo is too much to read line by line, and most of it isn't where the risk is. So: one pass to understand the repo and rank its risks, then a close read of the risky parts, a sample of the rest, and an honest account of which was which. The repo's size sets no limit (the budget in SKILL.md does), and there is no promise of full coverage.

The answer is a verdict in words, not PASS or NEEDS FIXES.

## Pass 1: understand it and rank the risks

Do this yourself. The repo's gate isn't run: read the latest pipeline instead. Small probes in a scratch copy, to show that a finding is real, are welcome in both passes and from every reader.

- **What it is for and where it stands.** The README, AGENTS.md and the project's plan if there is one. What is built, what is missing, what is switched off. A review that doesn't know the repo is a foundation with no product yet will judge it wrongly.
- **Its rules and its checks.** AGENTS.md, CONTRIBUTING.md and the CI file. Read the latest pipeline on the default branch: is it green, which jobs ran, which are allowed to fail, which checks exist only on someone's machine. Check the agent setup (the repo's instructions for AI agents) against the workspace's own standard, if it has one, and whether each firm rule is enforced by a check rather than only written down. Read the dependency audit: the pipeline's job if it has one, otherwise the package manager's audit command.
- **Its shape.** Files and lines per folder (`git ls-files`), leaving out dependencies, build output, lockfiles, generated and copied files. Say what you left out.
- **Its history.** The commits and merge requests: their size, whether each has one purpose, any merged on a red pipeline, any redone, any that left the default branch broken, and who wrote what (one person owning a risky area is a risk in itself).
- **The risk map.** Rank the areas by how much harm a mistake there could do and how likely one is:
  - where data comes in from outside;
  - sign-in, sessions and permissions;
  - money;
  - keeping one company's data apart from another's;
  - anything that talks to another system;
  - settings and secrets;
  - the build and deploy path;
  - the code with the weakest tests (use the coverage report if there is one);
  - the largest and most-changed files.

Then say which areas get the close read and which get sampled, and carry on.

## Pass 2: read the risky parts closely

- **The top of the risk map is read in full,** with `what-to-look-for.md`. When you can start agents, use up to four readers in parallel, one area each, and give each the repo's rules, its area, and what the repo is for. Ask each for its findings most serious first (the line, how it is triggered, whether it can be reached today, the fix), then one line each for anything smaller, so a real problem isn't cut off by a limit. When you can't start agents, read the areas yourself in order of risk, and say where you stopped.
- **The rest is sampled:** in each remaining area, the largest file, the most recently changed, and one typical file.
- **Across areas:**
  - One job, one way: is the same thing done in two different ways?
  - If someone broke this area tomorrow, what would notice: a test that CI runs, or only someone checking by hand? For the single riskiest area, try it for real: break a handful of its failure paths in a scratch copy and see whether its tests notice.
  - Can the checks themselves fail, or do some skip quietly or only warn?
  - Do the docs match the code?
- **A new repo:** compare its setup (CI, lint and type settings, structure, README and AGENTS.md) with two or three recent repos on the same stack in the same group or organisation. They are a reference, not law.
- **Open every serious finding yourself before you report it.** A reader's finding is a claim until you have seen the line, and when it rests on how the runtime behaves, until a small experiment in a scratch folder shows it. Say for each whether it can be reached today.

## Output

```
## Repo review: <repo> at <commit>
<Two or three plain sentences: how good it is, what stage it is at, and the one thing to do first.>

### Where it stands
<What is built, what isn't, the state of the pipeline and the tests.>

### What's strong
<Short. What to keep doing, with the file or commit that shows it.>

### Issues (most serious first)
1. **<What is wrong>** (high | medium | low; reachable today or not). `path/file:42`. How it is triggered. Why it matters. Fix.

### Commits and merges
<Size, purpose, pipeline discipline, anything merged on red or left broken.>

### What I read
<In full: … · Sampled: … · Not read: …>

### Next steps
1. <In order.>
```

Keep it to what a person can read in one sitting: about 60 to 90 lines. Explain a technical term in a few words the first time it appears. Write it to a file only when asked.
