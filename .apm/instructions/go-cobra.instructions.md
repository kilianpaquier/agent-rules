---
alwaysApply: false
applyTo: "**/cmd/**/*.go,**/cmd/**/*.go.*,**/cmd/*.go,**/cmd/*.go.*,**/internal/cobra/**/*.go,**/internal/cobra/**/*.go.*"
description: Go Cobra CLI conventions
globs: ["**/cmd/**/*.go", "**/cmd/**/*.go.*", "**/cmd/*.go", "**/cmd/*.go.*", "**/internal/cobra/**/*.go", "**/internal/cobra/**/*.go.*"]
paths: ["**/cmd/**/*.go", "**/cmd/**/*.go.*", "**/cmd/*.go", "**/cmd/*.go.*", "**/internal/cobra/**/*.go", "**/internal/cobra/**/*.go.*"]
trigger: glob
---

# Go Cobra CLI

Follow the [**Cobra** user guide](https://github.com/spf13/cobra/blob/main/site/content/user_guide.md) alongside these rules, which override it on any conflict.

## Structure

- Keep CLI code in its own package (*e.g.* `internal/cobra/`), one file per command plus its `_test.go`.
- Name constructors `{name}Cmd() *cobra.Command`, and pass shared state as parameters.
- Wire subcommands in a single top-level `Execute()`.

## Commands

- Use `RunE`.
- Set `SilenceErrors: true` and `SilenceUsage: true` on the root command.
- Print the error from `Execute()`, with the usage only for an unknown flag or command (`usage` in the example).
- Use `PersistentPreRunE` for cross-cutting setup (logger, working dir), and `PreRunE` for command-specific validation.

## Flags

- Enforce flag constraints with `MarkFlagRequired()` and the related `MarkFlags*` methods.
- Declare each flag name as a package-level constant in the file of the command that declares the flag, reused across files and tests.
- Name in help text what a command or flag acts on as the user knows it (*e.g.* "project configuration"), rather than the file storing it (`config.yml`).
- Read flag defaults from the environment through the package helpers `getenv()` and `coalesce()`, written in the CLI package when missing, in place of `viper`.
  - The `getenv` helper maps a kebab-case flag name to a `SCREAMING_SNAKE_CASE` env var.
  - The `coalesce` helper returns the first non-empty string, used as `coalesce(getenv(flagName), hardcodedDefault)` for a flag default.

## Example

```go
func Execute() {
	root := rootCmd()
	root.AddCommand(fooCmd())

	if err := root.Execute(); err != nil {
		subcmd, _, _ := root.Find(os.Args[1:])
		usage(root, subcmd, err) // print cmd usage for unknown flag / command errors
		os.Exit(1) //nolint:revive
	}
}

func rootCmd() *cobra.Command {
	logLevel := "info"
	cmd := &cobra.Command{ /* ... */ }
	cmd.PersistentFlags().StringVar(&logLevel, flagLogLevel, coalesce(getenv(flagLogLevel), logLevel), "set logging level")
	return cmd
}

// usage prints err, then cmd usage when err is an unknown flag or command.
func usage(root, cmd *cobra.Command, err error) { /* ... */ }
```
