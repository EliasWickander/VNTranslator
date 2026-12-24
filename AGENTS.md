# VNTranslator

## Agent Skills

Project guidance adds to each skill's own checks; missing guidance grants no permission. Where a heading defines nothing, use only the skill's own checks. Keep project knowledge here or in the documents it points to. Edit shared skills at their source, never in installed folders: updates overwrite them.

### Domain Knowledge

Read docs/design/overview.md for product behavior and scope.
Use GLOSSARY.md for project terminology.

### Architecture

Target Windows 11 x64 using C#, .NET 10 LTS and WPF.
Use native Windows APIs where appropriate, SQLite for
structured persistence and Windows credential storage for secrets.

Keep text acquisition, translation and presentation independently
replaceable and testable. Keep recognition and translation
independent of WPF.

Prefer one application with no separately managed services.
Use supporting processes only when their benefit is demonstrated.
Target portable, self-contained distribution.

### Impact Areas

For changes to gameplay behavior, check input interference,
stale translations, recognition accuracy, latency, resource
usage and behavior when the window loses focus.

For translation changes, check fidelity, terminology consistency,
conversation continuity, spoiler risks, privacy and API costs
against the translation rules in docs/design/overview.md.

### Code Quality

Prefer established .NET and Windows capabilities. Justify new
dependencies by demonstrated benefits, considering licensing,
maintenance, distribution and resource requirements.

Avoid speculative abstractions, public plugin infrastructure
and configuration for hypothetical use cases.

### Verification

Evaluate recognition, translation and gameplay independently.
Compare recognized Japanese against verified source text before
judging translation quality. Use independent bilingual references,
not fluency or model agreement alone.

Use synthetic material for committed tests. Keep actual game
screenshots local and outside version control. Test only opening
scenes and previously encountered content.

Use Secret Game -Killer Queen- DEPTH EDITION as the initial
gameplay target. Report measured latency, resource usage and
translation costs separately from correctness.

Obtain approval before paid benchmarks, substantial model
downloads or system-level installations. Keep paid requests
out of ordinary builds and automated test runs.

### Git Workflow

No project-specific Git workflow defined yet.

### Documentation

Keep lasting product designs in docs/design/, with overview.md
as the product overview. Keep terminology in GLOSSARY.md.

Keep temporary specifications and implementation plans together
under .plans/<feature>/. Distinguish committed behavior from
exploratory capabilities.
