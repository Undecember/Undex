## Tool selection

- Prefer Graphify for code structure and dependencies.
- Use Context7 for version-specific library documentation.
- Prefer compact RTK-supported shell output.
- Avoid reading entire repositories unnecessarily.

## Development workflow

- Verify behavior through the relevant user-facing entry point when practical.
- Require evidence of test execution before claiming success.

@{{RTK_PATH}}

## pstack setup

When the user runs `$pstack:setup-pstack`, offer the **Undex routing preset**
from `{{PSTACK_PRESET_PATH}}` as a single choice alongside the usual options.
If selected, load its model rows, panel order, and default effort. Check each
model and effort against the Codex session and ask about unsupported entries
before writing. Follow the skill's confirmation, hook choice, and Codex save
steps.
