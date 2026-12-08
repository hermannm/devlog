# devlog

Go library that provides utilities for structured logging, building on the standard
[`log/slog`](https://pkg.go.dev/log/slog) package. It consists of the following packages:

- `devlog` provides a [`slog.Handler`](https://pkg.go.dev/log/slog#Handler) with a human-readable
  output format, designed for local development and CLI tools
- `errlog` wraps a `slog.Handler` to transform logged errors into more structured attributes
- `ctxlog` lets you attach log attributes to a [`context.Context`](https://pkg.go.dev/context), so
  that all logs in the scope of that context include those attributes in their output
- `sloginit` provides utility functions for initializing the default `slog` handler with `errlog`'s
  and `ctxlog`'s wrapping handlers applied

Run `go get hermannm.dev/devlog` to add it to your project!

**Docs:** [pkg.go.dev/hermannm.dev/devlog](https://pkg.go.dev/hermannm.dev/devlog)

**Contents:**

- [Usage](#usage)
    - [Using the `devlog` output handler](#using-the-devlog-output-handler)
    - [Using
      `errlog` for structured error attributes](#using-errlog-for-structured-error-attributes)
    - [Using `ctxlog` for context attributes](#using-ctxlog-for-context-attributes)
- [Maintainer's guide](#maintainers-guide)
- [Credits](#credits)

## Usage

### Using the `devlog` output handler

`devlog.Handler` implements [`slog.Handler`](https://pkg.go.dev/log/slog#Handler), so it can handle
output for `slog`'s logging functions. It can be configured as follows:

<!-- @formatter:off -->
```go
import (
	"log/slog"

	"hermannm.dev/devlog"
	"hermannm.dev/devlog/sloginit"
)

func main() {
	slog.SetDefault(slog.New(devlog.NewHandler(os.Stdout, nil)))

	// Alternatively, use the sloginit package:
	sloginit.InitPrettyLogHandler(os.Stdout, nil)
}
```
<!-- @formatter:on -->

Logging with `slog` will now use this handler. So the following log:

<!-- @formatter:off -->
```go
slog.Info("Server started", "port", 8000, "environment", "DEV")
```
<!-- @formatter:on -->

...will give the following output (using a gruvbox terminal color scheme):

![Screenshot of log message in a terminal](https://github.com/hermannm/devlog/blob/780458879f01afbdf3ef0dcad2439626d029cea8/devlog-example-output-1.png?raw=true)

Structs, slices and other non-primitive types are encoded as pretty-formatted JSON, so this
example:

<!-- @formatter:off -->
```go
type Event struct {
	ID   int    `json:"id"`
	Type string `json:"type"`
}
event := Event{ID: 1000, Type: "ORDER_UPDATED"}

slog.Error("Failed to process event", "event", event)
```
<!-- @formatter:on -->

...gives this output:

![Screenshot of log message in a terminal](https://github.com/hermannm/devlog/blob/780458879f01afbdf3ef0dcad2439626d029cea8/devlog-example-output-2.png?raw=true)

`devlog`'s output is meant to be easily read by a developer working locally. However, you may want a
more structured format for production systems. You can get both by conditionally choosing the log
handler for your application, like this:

<!-- @formatter:off -->
```go
switch os.Getenv("ENVIRONMENT") {
case "LOCAL", "TEST":
	// Pretty-formatted logs for local development and tests
	sloginit.InitPrettyLogHandler(os.Stdout, nil)
default:
	// Structured JSON logs for deployed environments
	sloginit.InitJSONLogHandler(os.Stdout, nil)
}
```
<!-- @formatter:on -->

### Using `errlog` for structured error attributes

`errlog` transforms `slog.Attr`s with `error` values to give them more structure. You use it by
wrapping your `slog.Handler` with `errlog.NewHandler`:

<!-- @formatter:off -->
```go
import (
	"log/slog"
	"os"

	"hermannm.dev/devlog/errlog"
	"hermannm.dev/devlog/sloginit"
)

func main() {
	slog.SetDefault(
		slog.New(
			errlog.NewHandler(
				slog.NewJSONHandler(os.Stdout, nil),
			),
		),
	)

	// Alternatively, use sloginit, which applies errlog.NewHandler for you:
	sloginit.InitJSONLogHandler(os.Stdout, nil)
}
```
<!-- @formatter:on -->

Now, when you log errors with `slog` like this:

<!-- @formatter:off -->
```go
import (
	"errors"
	"fmt"
	"log/slog"
)

func main() {
	if err := fallibleFunction(); err != nil {
		slog.Error("Something went wrong", "error", err)
	}
}

func fallibleFunction() error {
	if err := innerFunction(); err != nil {
		return fmt.Errorf("inner function failed: %w", err)
	}
	return nil
}

func innerFunction() error {
	return errors.New("root cause")
}
```
<!-- @formatter:on -->

...you get the following JSON output:

<!-- @formatter:off -->
```json
{
  "time": "...",
  "level": "ERROR",
  "msg": "Something went wrong",
  "error": {
    "msg": "inner function failed",
    "cause": {
      "msg": "root cause"
    }
  }
}
```
<!-- @formatter:on -->

`devlog`'s pretty log handler recognizes `errlog`'s structure, and formats wrapped errors like this:

![Screenshot of log message in a terminal](https://github.com/hermannm/devlog/blob/780458879f01afbdf3ef0dcad2439626d029cea8/devlog-example-output-3.png?raw=true)

Here we've set `devlog.Options.RenameErrorAttrKey` to rename the `"error"` attribute to `"cause"`,
to avoid the repetition of `ERROR` logs with `error` attributes.

`errlog` also has special support for the
[`hermannm.dev/wrap`](https://pkg.go.dev/hermannm.dev/wrap) library, which lets you attach
`slog.Attr`s to errors (using
[`wrap.ErrorWithAttrs`](https://pkg.go.dev/hermannm.dev/wrap#ErrorWithAttrs)). `errlog` includes
such extra attrs next to `error.msg` in the log output, and `devlog` formats them appropriately.

### Using `ctxlog` for context attributes

`ctxlog` provides `ctxlog.WithAttrs`, a function for adding log attributes to a
[`context.Context`](https://pkg.go.dev/context). In order to use this, you must first wrap your
`slog.Handler` with `ctxlog.NewHandler`:

<!-- @formatter:off -->
```go
import (
	"log/slog"
	"os"

	"hermannm.dev/devlog/ctxlog"
	"hermannm.dev/devlog/sloginit"
)

func main() {
	slog.SetDefault(
		slog.New(
			ctxlog.NewHandler(
				slog.NewJSONHandler(os.Stdout, nil),
			),
		),
	)

	// Alternatively, use sloginit, which applies ctxlog.NewHandler for you:
	sloginit.InitJSONLogHandler(os.Stdout, nil)
}
```
<!-- @formatter:on -->

Now you can add context attributes with `ctxlog.WithAttrs`:

<!-- @formatter:off -->
```go
func processEvent(ctx context.Context, event Event) {
	ctx = ctxlog.WithAttrs(ctx, "eventId", event.ID)

	slog.InfoContext(ctx, "Processing event")
	// ...
	slog.InfoContext(ctx, "Successfully processed event")
}
```
<!-- @formatter:on -->

...giving this output:

<!-- @formatter:off -->
```json lines
{ "time":"...", "level": "INFO", "msg": "Processing event", "eventId": 1000 }
{ "time":"...", "level": "INFO", "msg": "Successfully processed event", "eventId": 1000 }
```
<!-- @formatter:on -->

This can help you trace all logs in the scope of this event's processing, by filtering on the
`eventId` in your log analysis tool. You may want to use [OpenTelemetry](https://opentelemetry.io/)
for more comprehensive tracing, but `ctxlog` lets you get basic tracing with just the standard
`slog` package.

## Maintainer's guide

### Publishing a new release

- Run tests and linter ([`golangci-lint`](https://golangci-lint.run/)):
  ```
  go test ./... && golangci-lint run
  ```
- Add an entry to `CHANGELOG.md` (with the current date)
    - Remember to update the link section, and bump the version for the `[Unreleased]` link
- Create commit and tag for the release (update `TAG` variable in below command):
  ```
  TAG=vX.Y.Z && git commit -m "Release ${TAG}" && git tag -a "${TAG}" -m "Release ${TAG}" && git log --oneline -2
  ```
- Push the commit and tag:
  ```
  git push && git push --tags
  ```
    - Our release workflow will then create a GitHub release with the pushed tag's changelog entry

## Credits

- [Jonathan Amsterdam](https://github.com/jba) for his fantastic
  [Guide to Writing
  `slog` Handlers](https://github.com/golang/example/blob/1d6d2400d4027025cb8edc86a139c9c581d672f7/slog-handler-guide/README.md)
