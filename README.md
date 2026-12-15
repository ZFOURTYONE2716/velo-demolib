# velo-demolib

A tiny demo package for [Velocode](https://github.com/ZFOURTYONE2716/velocode-dev)'s
`github:` dependency support. Pure Velocode, nothing to build.

## Use it

```sh
velocode new myapp
cd myapp
velocode add github:ZFOURTYONE2716/velo-demolib
```

Then in `src/main.velo`:

```velo
import "pkg:velo-demolib"

println(greet("world"))
println(shout("it works"))
println(str(sum_all([1, 2, 3, 4])))
```

The first build (or the `add` itself) downloads a tarball of this repo at a
pinned commit SHA into `.velo/cache/<sha>/` — the project's local package
cache. `velo.lock` records the exact SHA so installs are reproducible.
Delete `.velo/` to reset the environment; the next run re-fetches.

## API

- `greet(name: Str) -> Str`
- `double(n: Int) -> Int`
- `sum_all(xs: [Int]) -> Int`
- `shout(s: Str) -> Str` — ASCII upper-case copy
