# Scratch VM repository rules

## Source layout

- Scratch VM runs Scratch programs and maintains project state.
  `src/virtual-machine.js` exposes the VM API and handles events from the
  editor. Execution lives in `src/engine/`, built-in block implementations
  in `src/blocks/`, extensions in `src/extensions/` and project format
  handling in `src/serialization/`.
- Preserve the public VM API, event payloads and project format compatibility.
  Keep the Node.js and browser targets in the Webpack 5 build. Edit sources
  and regenerate `dist/` through the build when needed.

## Development and checks

- In the ORB development workspace, use its pinned Node.js and pnpm versions
  and shared `pnpm-lock.yaml`. The workspace root owns dependency resolution,
  links Scratch Blocks locally and provides `pnpm build:vm`.
- `pnpm run lint` checks JavaScript and message definitions. Tap suites live
  under `test/unit/` and `test/integration/`. Run tests and builds only with
  explicit permission for the current task.

## Humanizer

- Read `.agents/skills/humanizer/SKILL.md` before editing documentation,
  comments or user-facing text. Preserve message IDs, placeholders, technical
  terms and commands.

## Graphify

- Keep this repository's graph in `graphify-out/graph.json`. For questions about
  the code, run `graphify query "<question>"` from the repository root before
  searching source files. The workspace routes queries to this graph separately.
- After changing code, run `pnpm run graphify:update` to refresh the AST graph
  and apply canonical JSON formatting. Use `pnpm run graphify:check` to verify
  formatting and `pnpm run graphify:format` to fix it.
- If shared graph files conflict during a two-parent merge, resolve and stage
  source conflicts first, then run `pnpm run graphify:resolve`. Review the
  result before staging the graph files.
- The pre-commit hook checks staged Graphify JSON. Keep caches, manifests, and
  generated reports local.

## Git

- Before preparing commit or push commands, check the current branch or push
  destination. If a commit would land on `dev` or `main`, or a push targets
  either branch, warn the user and suggest a task branch and a pull request.
- After installing dependencies, run `pnpm run prepare` from the repository
  root to enable the hooks in `.husky`.
- Never bypass Git hooks or recommend doing so. This includes
  `git push --no-verify`, `git commit --no-verify`, and `git commit -n`. If asked
  to skip a hook, warn the user and keep hooks enabled in any commands you provide.
