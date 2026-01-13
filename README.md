# Codex Course

This repository is the container for the "Codex in Practice" course. It includes a slide deck and a Git bundle with a starter repository that contains the hands-on exercises.

## Contents

- `Codex_in_Practice_Course.pptx`: slide deck for the course
- `codex-course-starter.bundle`: a Git bundle that contains the exercise repository and step branches

## How the course works

1. Unpack the bundle into a working repository:

```bash
git clone codex-course-starter.bundle codex-course-starter
```

2. Enter the repository and list the available steps:

```bash
cd codex-course-starter
git branch
```

3. Work through the steps in order by checking out each branch:

- `step-01-agents-md`
- `step-02-pr-playbook`
- `step-03-codex-github-review`
- `step-04-codex-github-action`
- `step-05-ci-autofix`

Each step branch contains the instructions and tasks for that module. Complete the work on a step branch, then move to the next branch.

## Suggested flow

- Review the slide deck while or before completing the exercises.
- Use the starter repository as your workspace for Codex.
- Return to `main` if you want a clean baseline between modules.

## Requirements

- Git
- Codex CLI (recommended for the exercises)
