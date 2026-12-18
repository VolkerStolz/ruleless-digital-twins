# ONBOARDING.md

## Environment

- Work in general should proceed in a Git worktree rather than the primary checkout (e.g., under `.worktrees/`).
- This is a VSCode project: it needs to run inside the corresponding devcontainer (`.devcontainer/devcontainer.json`).
- When initializing the container without VSCode (e.g., directly on a terminal), the VSCode-specific `postCreateCommand` and `postStartCommand` from `.devcontainer/devcontainer.json` must still be executed manually.
- After setting up the container, the FMUs must be rebuilt according to the VSCode recipes in `.vscode/tasks.json` (e.g., "(Re)Build all OMC FMUs" and "Build all Python FMUs").

## Building

- `TestProject` (SmartNode/TestProject) needs `GitVersion=false` when building from a bind-mounted directory.

## Testing

- All test cases are relevant for development here, except those marked with `Category=NOCI` — exclude that category when running tests (e.g., `-trait- "Category=NOCI"`).
- Do not run any tests in parallel: the FMU-extraction mechanism is not race-free.

## Version Control

- Binary FMUs must never be added & committed to git automatically.
