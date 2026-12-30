# 🌸 Contributing to Ichika Examples

Thanks for wanting to help! This is a small project, so this guide is short. 🌷

## 🌱 Before you start

- Want to add or change an example? Open an issue first, especially for anything big, so we can agree on it before you spend time on it.
- Found a bug in Ichika itself? Report it in the [Ichika repo](https://github.com/storm8een/ichika/issues).
- New here? Look for issues labeled `good first issue`.

## Setup

1. Fork and clone the repo.
2. Go into an example folder: `cd 01-basic-routing`
3. Install dependencies: `bun install`
4. Run it with: `bun run dev`

## Adding an example

- Give it its own numbered folder with a `package.json`, a `dev` script and a README showing the requests to try.
- Keep it standalone and focused on one topic.
- Add a row for it in the main README.

## Workflow

- Branch from `dev` and open your pull request against `dev`. `main` only gets tested, verified work.
- Keep PRs small and focused on one thing.

## Commits

We use conventional commits: `fix:`, `feat:`, `docs:`, `chore:`. Emojis in commit messages are welcome. 🌸

## Code style

Ichika is explicitly typed: add explicit types and return types, and don't rely on inference.

Ichika is also class-based (OOP), so new features and utilities should be classes.

## Testing

Before opening a PR, make sure your example runs and the requests in its README work.

Thank you for helping Ichika bloom! 🌸