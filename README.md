# semver

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin [SemVer 2.0.0](https://semver.org/) parser, comparator, and compound version range matcher for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.20.0`).

## Features

- **Strict SemVer 2.0.0 Parsing (`Parse`)**: Validates `major.minor.patch[-pre][+build]`, rejects leading zeros in numeric identifiers, guards `major`/`minor`/`patch` against signed `I64` overflow, and validates dot-separated prerelease/build identifiers.
- **Spec-Compliant Precedence (`Compare`, `Equals`)**: Orders numeric vs. alphanumeric prerelease identifiers per SemVer 2.0.0 §11 and ignores build metadata during precedence comparison.
- **Full Compound Range Parser (`ParseRange`, `Range.Matches`, `Satisfies`)**:
  - `||` OR groups and space- or comma-separated AND clauses (e.g. `^1.2.0 || >=3.0.0 <4.0.0`, `>=1.0.0, <2.0.0`).
  - Hyphen ranges (`1.2.3 - 2.3.4`, partial `1.2 - 2.3`, major `1 - 2`).
  - Wildcards and partial versions (`1.2.x`, `1.*`, `*`, `1.2`, `1`).
  - Caret (`^1.2.0`, `^0.6.0`, `^0.0.3`, `^0.0`, `^1`), tilde (`~1.4.0`, `~1.2`, `~1`), and comparison operators (`>=`, `<=`, `>`, `<`, `=`).
  - SemVer 2.0 prerelease matching rules (prerelease versions only match comparators sharing the same `[major, minor, patch]` tuple with a prerelease tag).
- **Pre-compiled `Range`**: Parse a range expression once with `ParseRange` and evaluate repeatedly via `range.Matches(version)`.
- **Pure Lin**: Zero external dependencies, zero FFI, and zero `unsafe`.

## Installation

Add `lin-community/semver` to your `lin.toml`:

```toml
[dependencies]
"lin-community/semver" = "0.1.5"
```

```bash
lin fetch
```

## Usage

```lin
import semver

pub fun Main() -> I64 {
	let v = match semver.Parse("1.4.2") {
		.Ok(ver) => ver
		.Err(_) => return 1
	}
	Println("matches ^1.2.0: ${semver.Satisfies(v, "^1.2.0")}")
	Println("matches hyphen: ${semver.Satisfies(v, "1.2.0 - 2.0.0")}")
	Println("matches wildcard: ${semver.Satisfies(v, "1.4.x")}")

	let r = match semver.ParseRange("^1.2.0 || >=3.0.0 <4.0.0") {
		.Ok(rng) => rng
		.Err(_) => return 2
	}
	Println("compiled match: ${r.Matches(v)}")
	0
}
```

## Public API

- **Types**: `Version { major, minor, patch, pre, build }`, `Range`
- **Functions**: `Parse(raw) -> Version ! String`, `Compare(a, b) -> I64`, `ParseRange(spec) -> Range ! String`, `Satisfies(v, constraint) -> Bool`
- **`Version` Methods**: `ToString()`, `FormatInto(sb)`, `Equals(other)`
- **`Range` Methods**: `Matches(v) -> Bool`

## Benchmarks

Measured with official `Lin 0.22.0-rc.1` on `aarch64-macos` (`0 unsafe`, pure Lin):

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| Benchmark | Median (`0.1.4` -> `0.1.5`) | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchSemverParse` | 403.0 ns -> **114.1 ns** (3.53x) | 0.5% | 0 B | 0 (was 2) |
| `BenchSemverCompare` | 684.7 ns -> **63.1 ns** (10.85x) | 0.8% | 0 B | 0 (was 4) |
| `BenchSemverSatisfies` | 2.0 µs -> **289.0 ns** (6.92x) | 0.3% | 0 B | 0 (was 12) |
| `BenchSemverRangeMatches` | **30.8 ns** | 0.4% | 0 B | 0 |
| `BenchSemverFormatInto` | **118.8 ns** | 0.4% | 0 B | 0 |

## License

Apache-2.0
