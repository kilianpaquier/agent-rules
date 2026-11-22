---
alwaysApply: false
applyTo: "**/*_test.go,**/*_test.go.*"
description: Go test file conventions
globs: ["**/*_test.go", "**/*_test.go.*"]
paths: ["**/*_test.go", "**/*_test.go.*"]
trigger: glob
---

# Go tests

Follow these sources in order. A source that is missing, or too vague to settle the case, is completed by the next one for that point only:

1. The `go:go` skill (spf13), invoked, never consulted online
2. [**Google** Go Style Guide](https://google.github.io/styleguide/go/guide)
3. [**Uber** Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)

The rules in this file override all of them on any conflict.

## Package

- Write tests in the external package `package foo_test`.
- Use `package foo` where the project's existing tests do, matching the file you extend when a directory has both.

## Structure

- Write one `t.Run("<name>", func(t *testing.T) { ... })` subtest per case, named snake_case with a `success_` or `error_` prefix (*e.g.* `success_empty_input`, `error_invalid_json`).
- Match the subtest order and layout of a sibling `_test.go` in the package, and with none, put every `error_` subtest before the `success_` ones.
- Add a table-driven test (struct slice plus range) only when asked or when the file already uses one.
- Use `t.Cleanup(fn)` for teardown and state restore, and `t.TempDir()` for file I/O.
- From Go 1.24 (`go` directive in `go.mod`), call `t.Context()` inside each subtest, on that subtest's own `t`.
- Prefer literal fixtures (`testdata/` files, inline values) over builder helpers.

## Assertions

- Match the project's test library, and use the stdlib `testing` when it has none.
- Use `require.` (or an equivalent fail-fast) for preconditions, and `assert.` for the assertions themselves.

### Example

Stdlib:

```go
package files_test

import (
	"os"
	"path/filepath"
	"strings"
	"testing"

	"gitlab.com/org/project/internal/files"
)

func TestReadJSON(t *testing.T) {
	t.Run("error_invalid_json", func(t *testing.T) {
		// Arrange
		path := filepath.Join(t.TempDir(), "bad.json")
		if err := os.WriteFile(path, []byte("{invalid}"), 0o644); err != nil {
			t.Fatalf("write fixture: %v", err)
		}

		// Act
		var result map[string]any
		err := files.ReadJSON(path, &result)

		// Assert
		if err == nil || !strings.Contains(err.Error(), "unmarshal") {
			t.Errorf("got %v, want an error containing \"unmarshal\"", err)
		}
	})
}
```

[**Testify**](https://github.com/stretchr/testify):

```go
package files_test

import (
	"os"
	"path/filepath"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"

	"gitlab.com/org/project/internal/files"
)

func TestReadJSON(t *testing.T) {
	t.Run("error_invalid_json", func(t *testing.T) {
		// Arrange
		path := filepath.Join(t.TempDir(), "bad.json")
		require.NoError(t, os.WriteFile(path, []byte("{invalid}"), 0o644))

		// Act
		var result map[string]any
		err := files.ReadJSON(path, &result)

		// Assert
		assert.ErrorContains(t, err, "unmarshal")
	})
}
```
