# Repository instructions

## Python module path headers

The user requires the first physical line of every repository-owned Python
module, test, and script to be a repository-relative path comment in forward
slash form, for example `# src/main/main.py`. Apply this user-requested rule to
all new or modified first-party `.py` files. Keep it exact after moves or
renames. Formatters and refactors must retain the header.

Ordinary modules place the path comment first, before the module docstring;
preserve the docstring and keep any `from __future__` imports after it. For an
executable script with a shebang, keep the shebang first and put the path
comment second, and document that exception in the automated header check.
Keep encoding declarations within Python's valid first-two-line position.
Do not change required licenses. Exclude only generated, virtual-environment,
vendor, and version-control code from the repository check.

## Architecture and documentation maintenance

- Use docs/architecture.md for the implemented module map and dependency
  direction. Describe this codebase as it exists; do not assume full Clean
  Architecture compliance or add unsupported architectural constraints.
- Update the README, PCA runbook, and architecture overview when implemented
  pages, workflows, assumptions, calculations, outputs, or operating
  instructions materially change. Keep model assumptions distinct from
  commercial agreements and observed results.
- Update the editable PlantUML sources and rendered SVGs when their described
  components or workflows change. Keep diagram labels, prose, and source
  evidence consistent. Qualify the existing deployment PNG as illustrative or
  unverified unless deployment evidence supports its topology.
- For documentation changes, check source references, local links, Markdown
  structure, whitespace, and confidential content. For diagram changes, also
  check UML semantics, syntax, rendering, SVG structure, and visual readability.
  Do not describe static review as runtime verification.
- Treat healthcare-related model assumptions and commercial economics as
  potentially sensitive. Do not copy patient or customer records, credentials,
  private financial values, or confidential partnership terms into
  documentation or diagrams.
- Preserve pre-existing owner changes and untracked files. Review Git status
  before and after work, and stage or commit only when separately authorized
  for the exact files.
