---
alwaysApply: false
applyTo: "**/*.go,**/*.ts,**/*.tsx,**/*.js,**/*.jsx,**/*.mjs,**/*.py,**/*.rs,**/*.java,**/*.tf,**/*.tofu,**/*.hcl,**/*.nix,**/*.toml,**/*.yml,**/*.yaml,**/*.tmpl,**/*.just,**/*.mk,**/Justfile,**/justfile,**/Makefile,**/Dockerfile*,**/*.*sh,**/bin/*"
description: Language-neutral code and config conventions
globs: ["**/*.go", "**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx", "**/*.mjs", "**/*.py", "**/*.rs", "**/*.java", "**/*.tf", "**/*.tofu", "**/*.hcl", "**/*.nix", "**/*.toml", "**/*.yml", "**/*.yaml", "**/*.tmpl", "**/*.just", "**/*.mk", "**/Justfile", "**/justfile", "**/Makefile", "**/Dockerfile*", "**/*.*sh", "**/bin/*"]
paths: ["**/*.go", "**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx", "**/*.mjs", "**/*.py", "**/*.rs", "**/*.java", "**/*.tf", "**/*.tofu", "**/*.hcl", "**/*.nix", "**/*.toml", "**/*.yml", "**/*.yaml", "**/*.tmpl", "**/*.just", "**/*.mk", "**/Justfile", "**/justfile", "**/Makefile", "**/Dockerfile*", "**/*.*sh", "**/bin/*"]
trigger: glob
---

# Code

Language-neutral rules for code and config files. A language rule file overrides these where they conflict.

## Design

- Extract a function once a second call site needs it, and an interface once a second implementation exists.
- Handle the errors a signature can return, and trust the invariants its types and callers guarantee.
- Make one bulk request where a request per item would do.
- Order struct fields, interface methods, object keys and HCL blocks alphabetically, unless a language rule file or the file itself sets another order.
- Break an embedded program (jq, awk, regex, pipeline) at its stages, one per line.
- Silence a check (`//nolint`, `@ts-ignore`, `any`) only for a confirmed false positive that a language rule file allows or the user agreed to.

## Safety

- Validate input crossing a trust boundary (user input, network payload, file content).
- Build SQL, shell commands and paths from parameters, argument arrays or a path join checked against its base directory, never from concatenated untrusted input.
- Ship a regex with backtracking constructs on untrusted input only with the user's approval.

## Testing

- Fix a bug test-first where the repository tests that kind of file, and watch the test fail for the reported reason. After 3 failed attempts, stop and report what each showed.
- Test behaviour through the public entry points, one behaviour per test, and leave getters, constants and unreachable paths untested.
- Mark the phases `Arrange`, `Act` and `Assert` in the file's comment syntax (`// Arrange`, `# Arrange`), and drop the marker of an empty phase.
- Build multi-line inputs (config, fixtures, mocks) in `Arrange`, and inline a short value in the `Act` call when it fits on one line (*e.g.* a context, a literal).

## Comments

- Comment only a non-obvious fact (a hidden constraint, a subtle invariant, a bug workaround), in one sentence above the block, once, at the definition, and outside any embedded program.
- Put design rationale in the MR description, and describe the code as it is rather than what it replaced.
- End an own-line comment with a period, unless it is a structural marker (`// Arrange`), and a trailing comment without one.
- Wrap a comment at the formatter's limit, and split a line much longer than its neighbours at a transition word.
- Write every doc comment a language rule file requires, even for an obvious fact, with one bullet per case in an enumeration.
- Prefer an if/else or a switch over a ternary when a branch needs its own comment, placed directly above that branch.
