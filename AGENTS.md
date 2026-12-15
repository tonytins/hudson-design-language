# Project Guidelines

## Project Structure

<!--- Later -->

## Golden Rules

### Design Process

- **Iterate.** A first design or name is a draft. Rebuild clumsy parts as understanding improves.
- **Ask when a decision is open**, and explain the reasoning behind what you suggest. A request that starts a discussion ("discuss", "brainstorm", a question) gets an answer, not code.
- **Do one thing.** Give each program, function, type, command, or interface one clear purpose. Split separate jobs instead of growing an old one with unrelated options.
- **Make the pieces work together.** Prefer clear boundaries, simple inputs and outputs, and composition over monolithic machinery. Keep output free of extras and don't require interaction when composition can work.
- **Start small and try it.** Build a prototype early, keep it portable and understandable, and rebuild the clumsy parts. Prefer reuse and plain formats over local efficiency or custom interfaces that trap the work.
- **Keep it simple.** When approaches meet the same need, prefer the one with fewer parts, assumptions, and special cases. Don't mistake less code or a direct first version for simplicity: choose the shape that is easiest to understand, change, and get right, such as an interface that keeps policy apart from mechanism or a table in place of a branch chain. Keep complexity when a real requirement needs it; don't add machinery for a feature the project doesn't need yet.
- **Say what you're unsure of**: assumptions, unverified behavior, and what needs testing.

### Reduce Cognitive Complexity

- Write code so a reader can understand its behavior without carrying excessive detail in mind.
- Make the flow of behavior easy to follow; avoid unnecessary nesting, hidden control flow, or compressed logic that forces readers to reconstruct what happens.
- Keep necessary complexity visible rather than disguising it through indirection or shorter syntax.
- Refactor when the result is easier to understand in context, not merely shorter or different, and preserve behavior.

### Never Crash (Outranks Feature Work)

<!--- Later -->

### Voice

Trust the reader. Lead with the outcome or decision, explain only what matters, and stop. Use clear, direct language
and avoid padding.

- State what happened. Don't add a reason when the fact already says it.
- Give a remedy only when it is not obvious and the reader needs it.
- Explain uncertainty and trade-offs when they affect a decision.
- Keep questions for decisions the reader must make.
- Don't make software or an agent talk about itself.

### Credits

Document software in its own terms. Describe what it does and why it exists without repeatedly naming larger works
that inspired it.

- If another work is a meaningful inspiration, give it credit once in a dedicated `Credits` section or changelog.
- Do not repeat that credit throughout documentation or code unless it remains necessary for context.
- Credit directly derived code at the relevant place, such as beside the implementation in a comment.
- Credit a comparison or adaptation separately when it is useful for understanding an edge case or a direct relationship to the larger work.

## Design Language

The design language is written in [docs/README.md](docs/README.md): named color roles, token
scales, window anatomy, and components. Changes to the language go there first.

- Use a named role or token, never a raw color or ad-hoc size.
- Surfaces are three flat levels (`window`, `view`, `card`); shadows belong only to popovers and dialogs.
- The bar is the only toolbar; its color is a role so an application can brand it.
- Standalone buttons and tabs are rounded rectangles; grouped controls, switches, and sidebar rows are pills.

[docs/mockup.html](docs/mockup.html) is a self-contained, interactive reference screen for the language. Open it in
a browser to check light and dark palettes, branded and neutral bars, the narrow-window layout, and alternate
accents against the token definitions.


### Visual Checks

If DistroBox, Docker, or Apple Container are available, run visual checks on within a container, on a display number that's free.

```sh
Xvfb :99 -screen 0 1280x800x24 -nolisten tcp &
export DISPLAY=:99
```

If none of these environments are available, stop and say so.

## Code and Tests

<!--- Later -->

## Dependencies

<!--- Later -->

## Keeping Docs Current

- When a design decision changes, update [docs/README.md](docs/README.md) and the matching state
  in [docs/mockup.html](docs/mockup.html) together.
- Docs are for someone outside the project: spell out roles, tokens, and rules rather than pointing at examples.
- Keep the Credits section to one attribution per source; don't repeat inspiration throughout other sections.

## Personal Configuration

Keep personal preferences and machine-specific guidance in git-ignored `*.local` files or directories, such as
`AGENTS.local.md`, rather than here. Check for relevant local guidance before starting work.

