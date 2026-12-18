# semver

Pure-Lin SemVer 2.0.0 parser, comparator, and version constraint matcher.

## Installation

```toml
[dependencies]
"lin-community/semver" = "0.1.1"
```

## Usage

```lin
import semver

pub fun Main() -> I64 {
	let v = try semver.Parse("1.4.2")
	Println("matches ^1.2.0: ${semver.Satisfies(v, "^1.2.0")}")
	0
}
```

## License

Apache-2.0
