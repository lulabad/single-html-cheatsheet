# Single HTML Cheatsheet

A project-local skill for generating self-contained single-file HTML cheatsheets for any topic.

## About

This repository exists to hold and refine the `single-html-cheatsheet` skill. The skill turns researched or provided information into compact, readable cheatsheets where each cheatsheet is one standalone `.html` file with inline CSS and no required external assets.

The repository also includes evaluation prompts and agent guidance so changes to the skill can be tested without making the skill topic-specific.

## Features

- Project-local skill for generating single-file `.html` cheatsheets for any subject.
- Evaluation prompts that exercise different information types and layout constraints.
- Repository guidance for readable, self-contained, row-wise HTML reference layouts.
- No application runtime or package build step required.

## Repository layout

| Path                                                     | Purpose                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------- |
| `AGENTS.md`                                              | Repository instructions, output rules, and validation expectations. |
| `.agents\skills\single-html-cheatsheet\SKILL.md`         | The reusable project-local cheatsheet generation skill.             |
| `.agents\skills\single-html-cheatsheet\evals\evals.json` | Skill evaluation prompts and expected output criteria.              |

## Requirements

- Git
- GitHub Copilot CLI or another compatible agent environment that can load project-local skills
- Node.js/npm, only if you want to install via `npx skills`
- Python, only if you want to run the skill validation script

## Installing the skill

Agent skills are directories that contain a `SKILL.md` file. This repository stores the skill here:

```text
.agents\skills\single-html-cheatsheet
```

To add the skill to another project, copy the whole `single-html-cheatsheet` directory into one of Copilot CLI's supported project skill locations:

```text
.github\skills\single-html-cheatsheet
.claude\skills\single-html-cheatsheet
.agents\skills\single-html-cheatsheet
```

Then start Copilot CLI in that project, or reload skills in an existing session:

```text
/skills reload
/skills info single-html-cheatsheet
```

For personal use across projects, place the skill directory in `~\.copilot\skills` or `~\.agents\skills` instead.

### Alternative: install with the Skills CLI

The [Skills CLI](https://www.skills.sh/) can install skills from GitHub repositories. From the project where you want to use the skill, run:

```text
npx skills add lulabad/single-html-cheatsheet --skill single-html-cheatsheet --agent github-copilot
```

For a personal install available across projects, add `--global`:

```text
npx skills add lulabad/single-html-cheatsheet --skill single-html-cheatsheet --agent github-copilot --global
```

The Skills CLI is maintained at [vercel-labs/skills](https://github.com/vercel-labs/skills).

## Usage

Use the project-local `single-html-cheatsheet` skill when asking an agent to create a quick reference:

```text
Use the single-html-cheatsheet skill to create a compact standalone HTML cheatsheet for [topic].
```

Expected output is a single self-contained `.html` file unless the request explicitly asks for multiple variants. Generated files should use inline CSS, avoid required external assets, preserve readable structure, and keep visual scan order row-wise.

If multiple variants are requested, each variant should still be its own standalone `.html` file and should contain the same information.

## Developing the skill

Edit the project-local skill:

```text
.agents\skills\single-html-cheatsheet\SKILL.md
```

Keep the skill domain-agnostic. Put concrete test scenarios in `evals.json`, not in the general skill instructions.

When changing the skill, validate it with the local skill-creator validator if available:

```powershell
python C:\Users\alexa\.agents\skills\skill-creator\scripts\quick_validate.py .agents\skills\single-html-cheatsheet
```

## Contributing

Contributions should preserve the repository's core constraints:

- Cheatsheets are single self-contained `.html` files unless explicitly requested otherwise.
- The reusable skill stays generic and is not overfit to one example domain.
- Layouts preserve row-wise reading order and avoid accidental blank grid cells.
- Structured content remains readable, including code, config, lists, tables, and ordered procedures.

Before submitting changes, review `AGENTS.md` and update `evals.json` when adding new reusable behavior that should be tested.

## License

Single HTML Cheatsheet is licensed under the [MIT License](LICENSE).
