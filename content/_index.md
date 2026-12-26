---
title: fn
---

**`fn` uses a [gloo](https://github.com/gloo-foo/framework) command as an ordinary Go function.** A gloo command works on a stream of lines. Ordinary code has a text or a reader, and wants the same back.

- **Source:** [gloo-foo/fn](https://github.com/gloo-foo/fn)
- **API reference:** [pkg.go.dev/github.com/gloo-foo/fn](https://pkg.go.dev/github.com/gloo-foo/fn)

## Install

```sh
go get github.com/gloo-foo/fn
```

```go
import "github.com/gloo-foo/fn"
```

## Usage

`fn.Of` makes a `Pipeline` of commands, from left to right. The methods of the pipeline are functions of standard types.

```go
pipeline := fn.Of(upper(), keepNonEmpty()) // fn.Pipeline
run := pipeline.String                     // func(string) (string, error)

out, err := run("hello\n\nworld") // "HELLO\nWORLD\n"
```

A command is a `gloo.Command[[]byte, []byte]`. Use a `cmd-*` command, such as `Cat`, `Grep` or `Sort`, or make one from the `patterns` of the framework:

```go
func upper() gloo.Command[[]byte, []byte] {
    return patterns.Map(func(line []byte) ([]byte, error) {
        return bytes.ToUpper(line), nil
    })
}
```

### Methods

| Method | Input | Output |
|---|---|---|
| `Bytes` | `[]byte` | the whole output |
| `String` | `string` | the whole output |
| `Lines` | `[]byte` | the lines, without their newlines |
| `Reader` | `io.Reader` | an `io.ReadCloser`, for input without an end |

Each method has a second form that takes a context: `BytesContext`, `StringContext`, `LinesContext` and `ReaderContext`. If the context ends, the pipeline stops.

```go
r := fn.Of(upper()).Reader(strings.NewReader("one\ntwo"))
defer r.Close()
data, err := io.ReadAll(r) // "ONE\nTWO\n"
```

## Rules

- Each line of the output ends with a newline, as in a shell: `fn.Of(cat).String("abc")` returns `"abc\n"`.
- If a command fails, `Bytes`, `String` and `Lines` return only the error.
- A `Pipeline` is an immutable value. Goroutines can share it.
- The commands behind a `Reader` run only as far as you read.
- You MUST read a `Reader` to the end or close it. Without one of the two, its commands wait and do not end.
- `Close` ends the commands, also if they have no output yet.
