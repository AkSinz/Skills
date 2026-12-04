# Skills

Skills for coding agents, one folder each.

- `code-review/`: reviews a change (uncommitted work, a commit, a branch or a merge request) or a whole repo, and reports; it never edits. A change gets PASS or NEEDS FIXES.

## Install
Link a skill's folder into your agent's skills folder. For Claude Code: `ln -s <this repo>/code-review ~/.claude/skills/code-review`. For another agent, use its own skills location.
