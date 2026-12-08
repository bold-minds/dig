# dig

[![tests](https://github.com/bold-minds/dig/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/dig/actions/workflows/test.yaml)
[![Coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/b7c7229cdcdfd017b45cfdb99de88250/raw/coverage.json)](https://github.com/bold-minds/dig/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/dig.svg)](https://pkg.go.dev/github.com/bold-minds/dig)
[![License: MIT](https://img.shields.io/github/license/bold-minds/dig)](LICENSE)

Nested data navigation for Go, one line: read a value out of decoded JSON or YAML without a chain of type assertions.

## Why

Code that reads JSON, YAML or API responses decoded into `any` ends up with chains of `.(map[string]any)` assertions. The short form panics on any mismatch:

```go
addr := data.(map[string]any)["user"].(map[string]any)["contact"].(map[string]any)["address"].(string)
```

The safe form checks every step:

```go
root, ok := data.(map[string]any)
if !ok {
	return
}
user, ok := root["user"].(map[string]any)
if !ok {
	return
}
contact, ok := user["contact"].(map[string]any)
if !ok {
	return
}
addr, ok := contact["address"].(string)
if !ok {
	return
}
```

`dig` does it in one call that never panics:

```go
addr, ok := dig.Dig[string](data, "user", "contact", "address")
```

Four functions, one file, no dependencies, no reflection.

## Install

```bash
go get github.com/bold-minds/dig
```

Requires Go 1.26 or later (see `go.mod`).

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"

	"github.com/bold-minds/dig"
)

func main() {
	raw := []byte(`{
		"user": {
			"name": "Alice",
			"age": 30,
			"posts": [
				{"title": "First post"},
				{"title": "Second post"}
			]
		}
	}`)

	var data any
	if err := json.Unmarshal(raw, &data); err != nil {
		panic(err)
	}

	// Ask for the type encoding/json produces: JSON numbers are float64,
	// strings are string, arrays are []any, objects are map[string]any.
	name, _ := dig.Dig[string](data, "user", "name")
	age, _ := dig.Dig[float64](data, "user", "age")
	fmt.Println(name, age)

	// Map keys and slice indices mix in one path.
	title, _ := dig.Dig[string](data, "user", "posts", 1, "title")
	fmt.Println(title)

	// Fallback when the path is missing.
	fmt.Println(dig.DigOr(data, "member", "user", "role"))

	// Existence check.
	fmt.Println(dig.Has(data, "user", "posts"), dig.Has(data, "user", "email"))
}
```

Output:

```text
Alice 30
Second post
member
true false
```

## API

### `func Dig[T any](data any, path ...any) (T, bool)`

Walks `path` through `data` and returns the leaf if its type is exactly `T`. Returns `(zero, false)` if a key is missing, an index is out of range, an intermediate value is the wrong type, or the leaf is not a `T`.

There is no conversion at the leaf: a JSON number is `float64`, so `Dig[int]` on it returns `(0, false)`. For conversion, take the raw value with `At` and pass it to [`bold-minds/to`](https://github.com/bold-minds/to):

```go
raw, _ := dig.At(data, "count")
n := to.Int(raw)
```

A literal `nil` leaf is a success when `T` is an interface type (`Dig[any]` returns `(nil, true)`) and a failure for a concrete `T`.

### `func DigOr[T any](data any, fallback T, path ...any) T`

`Dig`, returning `fallback` on any failure. The fallback's type is `T`, so use the decoded type: `30.0` (a `float64`) for a JSON number, not `30`.

```go
package main

import (
	"encoding/json"
	"fmt"

	"github.com/bold-minds/dig"
)

func main() {
	var cfg any
	if err := json.Unmarshal([]byte(`{"server": {"timeout_seconds": 5}}`), &cfg); err != nil {
		panic(err)
	}

	timeout := dig.DigOr(cfg, 30.0, "server", "timeout_seconds")
	host := dig.DigOr(cfg, "localhost", "server", "host")
	debug := dig.DigOr(cfg, false, "logging", "debug")
	fmt.Println(timeout, host, debug)
}
```

Output:

```text
5 localhost false
```

### `func Has(data any, path ...any) bool`

Reports whether `path` resolves to a value, of any type.

### `func At(data any, path ...any) (any, bool)`

Returns the raw value at `path` with no type check, for when you need to switch on its type. Same result as `Dig[any]`.

### Paths

Each path element is matched against the type of the current node:

| Current node | Path element | Action |
|---|---|---|
| `map[string]any` | `string` | look up the key |
| `map[any]any` | `string`, `bool`, `int`, `int8`–`int64`, `uint`, `uint8`–`uint64`, `float32`, `float64` | look up the key |
| `[]any` | `int`, non-negative | index into the slice |
| anything else | anything | fail with `(zero, false)` |

- **Slice indices must be exactly `int`.** An `int64`, `uint` or `float64` index fails; convert with `int(i)` first. This matters for an index read from JSON, which arrives as `float64`.
- **`map[any]any` keys are limited to the types above.** Any other key type (`uintptr`, complex numbers, structs, arrays, pointers, slices) fails, even when the map holds such a key. The list keeps an unhashable key such as a slice from panicking inside Go's map lookup.
- **Only `map[string]any`, `map[any]any` and `[]any` are walked.** These are what `encoding/json` and most YAML decoders produce when decoding into `any`. Typed containers such as `map[string]string` or `[]string` stop the walk with `(zero, false)`.

## Guarantees and limitations

- **Never panics** on any input: nil data, wrong intermediate types, out-of-range indices, missing keys, unhashable keys.
- **Never modifies its input**, and is safe for concurrent use as long as nobody mutates the data concurrently.
- **Returned slices and maps are not copies.** Changing a returned `[]any` or `map[string]any` changes the source data.
- **No reflection, no allocations in the walk.** A path passed as literal arguments stays on the caller's stack; a `[]any` you build and pass with `path...` is allocated where you build it.
- **No conversion, no path syntax.** `dig` does not parse `"user.posts[1]"` strings or convert leaf values; use `to` for conversion.

### Benchmarks

`go test -bench . -benchmem -run '^$' -count 1`, Go 1.26.0, linux/amd64, Intel Core Ultra 9 275HX:

```text
BenchmarkDig_Shallow-24                        	192550200	         6.107 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_Deep-24                           	50695868	        23.29 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_Mixed-24                          	100000000	        11.23 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_Miss-24                           	171095188	         7.024 ns/op	       0 B/op	       0 allocs/op
BenchmarkDigOr_Hit-24                          	196845279	         6.070 ns/op	       0 B/op	       0 allocs/op
BenchmarkDigOr_Miss-24                         	170308531	         7.033 ns/op	       0 B/op	       0 allocs/op
BenchmarkHas_Hit-24                            	215030446	         5.475 ns/op	       0 B/op	       0 allocs/op
BenchmarkHas_Miss-24                           	189598543	         6.355 ns/op	       0 B/op	       0 allocs/op
BenchmarkAt_Hit-24                             	219170722	         5.289 ns/op	       0 B/op	       0 allocs/op
BenchmarkAt_Miss-24                            	179800434	         6.745 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_MapAnyAny_StringKey-24            	104340058	        11.43 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_MapAnyAny_IntKey-24               	124766293	         9.647 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_MapAnyAny_Miss-24                 	177613460	         6.946 ns/op	       0 B/op	       0 allocs/op
BenchmarkDig_MapAnyAny_NonWhitelistedKey-24    	452660920	         2.508 ns/op	       0 B/op	       0 allocs/op
```

`Deep` walks five nested maps.

## Related bold-minds packages

- [`to`](https://github.com/bold-minds/to): value conversion with fallbacks. Pair it with `At` when the leaf needs converting.
- [`cond`](https://github.com/bold-minds/cond): a typed ternary and a blank-value check.
- [`each`](https://github.com/bold-minds/each): find, filter and group over slices.

## License

MIT. See [LICENSE](LICENSE).
