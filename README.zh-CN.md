# semver

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.20.0`）的零依赖纯 Lin [SemVer 2.0.0](https://semver.org/) 解析、比较与复合版本范围匹配库。

## 核心特性

- **严格 SemVer 2.0.0 解析（`Parse`）**：完整校验 `major.minor.patch[-pre][+build]`，拒绝数字标识前导零，防范 `I64` 整数溢出，并校验点分隔的预发布与构建元数据标识符。
- **符合规范的优先级比较（`Compare`、`Equals`）**：遵循 SemVer 2.0.0 §11 对数字与字母数字预发布标识排序，优先级比较时忽略构建元数据。
- **完整复合范围解析器（`ParseRange`、`Range.Matches`、`Satisfies`）**：
  - `||` 或（OR）组合以及空格/逗号分隔的与（AND）子句（如 `^1.2.0 || >=3.0.0 <4.0.0`、`>=1.0.0, <2.0.0`）。
  - 连字符范围（`1.2.3 - 2.3.4`、部分版本 `1.2 - 2.3`、主版本 `1 - 2`）。
  - 通配符与部分版本号（`1.2.x`、`1.*`、`*`、`1.2`、`1`）。
  - 插入符（`^1.2.0`、`^0.6.0`、`^0.0.3`、`^0.0`、`^1`）、波浪号（`~1.4.0`、`~1.2`、`~1`）以及比较操作符（`>=`、`<=`、`>`、`<`、`=`）。
  - SemVer 2.0 预发布版本匹配规则（仅当比较器包含预发布标签且 `[major, minor, patch]` 三元组相同时匹配）。
- **预编译 `Range`**：通过 `ParseRange` 预编译一次表达式，再反复调用 `range.Matches(version)` 高效匹配。
- **纯 Lin**：零第三方依赖、零 FFI、零 `unsafe`。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/semver" = "0.1.5"
```

```bash
lin fetch
```

## 使用示例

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

## 公开 API

- **类型**：`Version { major, minor, patch, pre, build }`、`Range`
- **函数**：`Parse(raw) -> Version ! String`、`Compare(a, b) -> I64`、`ParseRange(spec) -> Range ! String`、`Satisfies(v, constraint) -> Bool`
- **`Version` 方法**：`ToString()`、`FormatInto(sb)`、`Equals(other)`
- **`Range` 方法**：`Matches(v) -> Bool`

## 性能基线

在官方 `Lin 0.22.0-rc.1`（`aarch64-macos`，`0 unsafe` 纯 Lin）下实测：

```bash
lin bench --opt speed --samples 5 --time 200ms .
```

| 基准 | 中位数（`0.1.4` -> `0.1.5`） | ± | B/op | allocs/op |
|---|---:|---:|---:|---:|
| `BenchSemverParse` | 403.0 ns -> **114.1 ns** (3.53x) | 0.5% | 0 B | 0 (原 2) |
| `BenchSemverCompare` | 684.7 ns -> **63.1 ns** (10.85x) | 0.8% | 0 B | 0 (原 4) |
| `BenchSemverSatisfies` | 2.0 µs -> **289.0 ns** (6.92x) | 0.3% | 0 B | 0 (原 12) |
| `BenchSemverRangeMatches` | **30.8 ns** | 0.4% | 0 B | 0 |
| `BenchSemverFormatInto` | **118.8 ns** | 0.4% | 0 B | 0 |

## 许可证

Apache-2.0
