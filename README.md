# Spekk Skills

Community skills for the [Spekk CLI](https://github.com/spekk-ai/spekk-cli) — extend the coach, builder, and observer agents with reusable workflows.

## Structure

```
coach/       # Skills for the Coach Agent (spec creation & refinement)
builder/     # Skills for the Builder Agent (implementation)
observer/    # Skills for the Observer Agent (spec-code drift monitoring)
```

## Installing a skill

```bash
spekk install coach meeting-notes          # install to current project
spekk install coach meeting-notes --global # install for all projects
spekk install --list coach                 # browse available skills
```

## Writing a skill

A skill is a single Markdown file (`.md`) placed in the appropriate agent directory. It contains instructions that get injected into the agent's context when invoked.

```bash
spekk coach my-skill      # runs coach with your skill
spekk builder my-skill    # runs builder with your skill
spekk observer my-skill   # runs observer with your skill
```

## Contributing

1. Fork this repo
2. Add your skill as a `.md` file in the appropriate agent folder
3. Open a PR with a brief description of what the skill does
