# Codex Parallel Task Runner Skill

A Codex skill that turns complex requests into coordinated parallel workstreams and one verified final result.

It creates a concrete execution brief, defines what done means, assigns independent goals to agents, integrates their work, and checks the complete outcome before reporting back.

## What It Does

- Converts a raw request into an actionable execution brief
- Defines completion criteria and verification evidence
- Finds workstreams that can genuinely run in parallel
- Gives every agent a bounded goal, ownership, and checks
- Resolves conflicts and integrates results
- Prevents disconnected agent outputs from becoming the final answer
- Runs a completion gate across the full request

## Installation

Install directly from GitHub:

```bash
npx --yes github:zixun-ai/codex-parallel-task-runner-skill
```

This installs the skill into:

```text
~/.codex/skills/parallel-task-runner
```

Restart Codex after installation.

### Claude Code

The skill also works in Claude Code. Install it into your Claude Code skills folder:

```bash
npx --yes github:zixun-ai/codex-parallel-task-runner-skill --skills-dir ~/.claude/skills
```

Restart Claude Code, then ask for it by name, for example "Use the parallel-task-runner skill to ...".

## Usage

Run a complex task with parallel agents:

```text
Use $parallel-task-runner to research, design, build, and verify this product idea: ...
```

Parallelize a repository task:

```text
Use $parallel-task-runner to split this feature into independent implementation and test workstreams, then deliver the integrated result.
```

Create only the plan:

```text
Use $parallel-task-runner in plan-only mode to design parallel goals for this task: ...
```

## Modes

- `run`: plan, dispatch, synthesize, and verify
- `plan-only`: create the execution brief and parallel workstreams without dispatching

The skill avoids parallelism when direct execution would be faster or safer.

## Output

The final result includes:

```text
Completed outcome
Integrated artifact or answer
Verification performed
Remaining limitations, if any
```

## Manual Installation

```bash
git clone https://github.com/zixun-ai/codex-parallel-task-runner-skill.git
mkdir -p ~/.codex/skills
cp -R codex-parallel-task-runner-skill/parallel-task-runner ~/.codex/skills/parallel-task-runner
```

Restart Codex.

## Troubleshooting

If Codex does not recognize `$parallel-task-runner`, restart Codex and confirm this file exists:

```text
~/.codex/skills/parallel-task-runner/SKILL.md
```

## License

MIT
