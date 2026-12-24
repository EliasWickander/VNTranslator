# Safety

Before declaring anything unused, renaming, or editing a data file, read the project's instructions for editing restrictions, and its Code Quality guidance and the documents it points to. The guidance names where the project refers to code by name, ID or stored value, how to rename safely, and which data files may be edited. Both add to the checks below, which apply in every project.

## Proving something is unused

A source-code search alone is not enough. Before reporting a symbol, file or asset as dead, check each of these. If any is inconclusive, keep the finding at Judgment tier (Migration tier when a stored, bound or name-resolved reference could exist), say what couldn't be confirmed, and delete nothing until it is confirmed or the user approves with that gap stated.

1. **Code references** — grep the name across the whole codebase, including vendored and toolkit code that the project excludes from edits (it may call through interfaces or base classes).
2. **String and reflection references** — `nameof(...)`, reflection, dynamic invocation, message dispatch by name, routing and dependency-injection registration.
3. **Data, config, markup and bindings** — data files, config, scenes, templates and UI bindings that refer to code by name, path or ID. Names aren't unique: confirm each match points at the same type.
4. **Framework entry points** — lifecycle callbacks, handlers and methods a runtime, framework or code generator calls by convention or attribute. Never dead by grep logic alone.
5. **Interface implementations and overrides** — used if the interface or base member is used.
6. **Files referenced by ID or path** — when data refers to a file by a generated ID, read the ID from where the tool stores it and grep for it; when code loads a file by path, grep the path string.
7. **Build, editor and tooling usage** — build scripts, editor extensions, code generators, CLI tools and tests.
8. **Enum members** — a member with no code references may still be stored by number. Removing or reordering members can silently change what stored numbers mean. Compare old and new values, including explicit assignments. Unless only appending, ask the user to check the stored data.

## Renaming safely

Renames that break stored references fail at runtime or silently, not at compile time.

- **Stored names** — serialized fields, persisted schema fields and config keys: keep the old name readable through the language's or framework's rename alias, or migrate the stored data. An alias must stay until every stored record or file has been rewritten; tell the user.
- **Types tied to files** — where the language, framework or data ties a type to its file name or to an ID stored beside the file, rename the file and its ID file together with the move tool. Never delete and recreate.
- **Names in data and bindings** — update every binding, config entry or data entry that names the member; renaming a type also changes every qualified name that includes it.
- **Callback names** — use `nameof` or the language's equivalent so the compiler catches mismatches.
- **Remote and public interfaces** — renaming members other processes call or deserialize changes that contract. Follow the project's Architecture guidance on compatibility; if it has none, treat it as a breaking change and ask.
- **Paths loaded at runtime** — update every path string that loads a renamed or moved file.

## Editing tool-owned and generated data files

- Edit these files only through a procedure the project's instructions or guidance explicitly permit, within its exact limits. Anything else is **User work**.
- List every such file touched in the batch summary.

## Verification

After each batch:

1. **Compile** — check diagnostics on every touched file, and run the build and tests the project's Verification guidance names (if none, the ones the repository's scripts or CI run).
2. **Tool-side checks** — the checks the project's guidance names for changed source or data files, such as reopening them in the tool that owns them.
3. **Manual check list** — name the specific flows that exercise the changed code (e.g. "checkout: apply a coupon, pay"). Use the manual-check setups in the project's Verification guidance.
4. **Behavior change findings** — describe the observable difference the user should now see.
