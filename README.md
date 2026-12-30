# Code from the articles

> **This repository moved.** The code now lives in
> [gamedev-blog-code](https://github.com/LuigiVanacore/gamedev-blog-code), with one folder for each
> article. This copy is archived and will not change.

Runnable code behind the benchmarks and examples on the blog. Every number
published in an article was produced by the code in here.

| Directory | Article | Run it |
| --- | --- | --- |
| `ecs-benchmark/` | [ECS in Go: Dense Arrays vs Interfaces](https://luigivanacore.com/go/ecs-in-go-dense-arrays-vs-interfaces/) | `go test -bench=. -benchmem` |
| `ebitengine-first-loop/` | [Your First Game Loop in Ebitengine](https://luigivanacore.com/go/first-game-loop-ebitengine/) | `go run .` |
| `gc-probe/` | [Why Go for Game Development](https://luigivanacore.com/go/why-go-for-game-development/) | `go run .` |
| `libgdx-first-loop/` | [Your First Game Loop in LibGDX](https://luigivanacore.com/java/first-game-loop-libgdx/) | `gradle run` |
| `java-gc-probe/` | [GC Tuning for a 60 FPS Java Game Loop](https://luigivanacore.com/java/gc-tuning-60fps-java-game-loop/) | `java -XX:+UseZGC -Xmx512m GcProbe.java 1024` |
| `godot-benchmarks/` | [Does Static Typing Make GDScript Faster?](https://luigivanacore.com/godot/does-static-typing-make-gdscript-faster/) | `godot --headless --path . --script res://bench.gd` |
| `godot-benchmarks/fsm/` | [State Machines in Godot 4](https://luigivanacore.com/godot/state-machines-godot-4/) | `godot --headless --path . --import` then `--script res://fsm_test.gd` |
| `godot-autoloads/` | [Godot 4 Autoloads: What Deserves to Be Global?](https://luigivanacore.com/godot/autoloads-event-bus-godot-4/) | `godot --headless --path . --import` then `godot --headless --path .` |
| `godot-custom-resources/` | [Custom Resources in Godot 4](https://luigivanacore.com/godot/custom-resources-godot-4/) | the same two commands, then `--script res://measure.gd` |
| `limboai-examples/wander/` | A first behavior tree with LimboAI | `godot --headless --fixed-fps 60 --path . --script res://wander/trace.gd` |
| `limboai-examples/guard/` | State machine or behavior tree, compared | `godot --headless --path . --script res://guard/compare.gd` |
| `limboai-examples/battle/` | Turn-based enemy AI with LimboAI | `godot --headless --path . --script res://battle/simulate.gd` |

The LimboAI examples need the LimboAI extension in `limboai-examples/addons/limboai`
([releases](https://github.com/limbonaut/limboai/releases)) and one run of
`godot --headless --path . --import`. Tested with Godot 4.7.2 and LimboAI 1.8.1, and
with Godot 4.8 and LimboAI 1.9.0.

## Reference results

Measured on Intel Core Ultra 5 225U (14 logical cores), Windows 11, Go 1.26.4
`windows/amd64`, Ebitengine v2.9.9. Your numbers will differ — that is the
point of shipping the code.

### ECS layouts — time per full pass

| Entities | Interface slice | Map | Dense arrays |
| --- | --- | --- | --- |
| 1,000 | 4.67 µs | 14.31 µs | 0.46 µs |
| 10,000 | 46.72 µs | 143.13 µs | 6.48 µs |
| 100,000 | 787.8 µs | 2.296 ms | 98.6 µs |
| 1,000,000 | 10.58 ms | 25.85 ms | 2.32 ms |

All three: **0 allocations per operation**.

### Heap footprint — 100,000 entities, 4 components each

| Layout | Heap | Per entity | Heap objects |
| --- | --- | --- | --- |
| Interface slice | 13.70 MB | 143.6 B | ~400,000 |
| Map | 30.52 MB | 320.1 B | ~500,000 |
| Dense arrays | 4.59 MB | 48.1 B | 4 |

### Random lookup — 10,000 lookups by entity ID

| | Total | Per lookup |
| --- | --- | --- |
| `map[uint32]int` | 63.08 µs | 6.31 ns |
| Sparse set | 6.92 µs | 0.69 ns |

### GC pressure — 3,600 frames, 20,000 entities

| Per-frame garbage | Total allocated | GC cycles | Wall time |
| --- | --- | --- | --- |
| none | 0 MB | 0 | 103 ms |
| 64 KB | 247 MB | 77 | 171 ms |
| 1 MB | 3,937 MB | 1,138 | 892 ms |

Worst stop-the-world pause at 1 MB/frame landed in the 5.24–6.29 ms bucket.

### Java collectors — paced 60 FPS loop, 1,200 frames, `-Xmx512m`

Temurin 25.0.3+9 LTS. "Work per frame" excludes the sleep to the frame deadline.

At 1 MB/frame (60 MB/s):

| Collector | p50 | p99 | p99.9 | max | Collections | GC time |
| --- | --- | --- | --- | --- | --- | --- |
| G1 | 0.172 ms | 1.203 ms | 3.199 ms | 4.890 ms | 16 | 29 ms |
| ZGC | 0.189 ms | 0.609 ms | 0.993 ms | 1.240 ms | 82 | 205 ms |
| Parallel | 0.158 ms | 0.477 ms | 1.292 ms | 1.799 ms | 8 | 5 ms |
| Serial | 0.157 ms | 1.050 ms | 6.654 ms | 8.356 ms | 21 | 43 ms |

At 4 MB/frame (240 MB/s):

| Collector | p50 | p99 | p99.9 | max | Collections | GC time |
| --- | --- | --- | --- | --- | --- | --- |
| G1 | 0.554 ms | 1.942 ms | 2.280 ms | 2.567 ms | 39 | 44 ms |
| ZGC | 0.542 ms | 1.190 ms | 1.619 ms | 2.753 ms | 142 | 297 ms |
| Parallel | 0.509 ms | 2.234 ms | 3.097 ms | 3.221 ms | 64 | 75 ms |
| Serial | 0.554 ms | 2.259 ms | 2.472 ms | 2.511 ms | 86 | 100 ms |

Missed frames: **0 / 1200 in all eight runs.**

### LibGDX 1.14.2 distribution size — minimal game, no assets

| Artifact | Size |
| --- | --- |
| Application JAR | 3.2 KB |
| Dependency JARs, all platforms | 14 MB |
| Dependency JARs, Windows x64 only | 7.83 MB |
| `jlink` runtime (`java.base`, `java.desktop`, `jdk.unsupported`, `--compress=zip-9`) | 49 MB |

### Godot 4.7 — GDScript, headless, best-of-9, three full repetitions

Ratios only. Absolute times on this machine varied up to 1.7× between runs for
identical code — the CPU is a hybrid P/E-core design and the scheduler moves the
benchmark between core types. These are also **editor-build** numbers; GDScript
runs with debug checks enabled there and an exported release build is faster.

**Reproduced across all three runs:**

| Comparison | Run A | Run B | Run C |
| --- | --- | --- | --- |
| `Array[float]` vs untyped `Array` | 1.93× | 1.57× | 1.90× faster |
| `PackedFloat32Array` vs untyped `Array` | 1.95× | 1.52× | 2.05× faster |
| `get_node(^"X")` vs cached reference | 2.72× | 2.44× | 3.74× slower |
| `get_node("X")` string vs `^""` literal | 1.43× | 1.50× | 1.35× slower |
| `signal emit` vs direct call (6 runs) | 1.1×–2.2× slower | | |
| 3 signal listeners vs 1 | 1.81× | 2.26× | 1.97× slower |

**Did NOT reproduce — not published as findings:**

| Comparison | Run A | Run B | Run C | Verdict |
| --- | --- | --- | --- | --- |
| Typed vs untyped local variables | 1.47× faster | 1.36× slower | 1.89× slower | sign flipped |
| Typed vs untyped function signatures | 1.22× faster | 1.08× faster | 1.03× slower | within noise |
| `Callable.call()` vs direct call | 1.39× faster | 1.23× faster | 0.94×, 0.95× | noise |

That last row nearly became a headline. It survived a re-test specifically
designed to break ordering artifacts (reversed and interleaved), then evaporated
on the third and fourth runs. Two confirmations were not enough.

> **The Go and Java GC numbers are not comparable.** The Go probe runs its loop
> unpaced; the Java probe is paced to a real 60 FPS cadence, which gives
> concurrent collectors slack they are designed to exploit. Comparing them
> directly would flatter Java for reasons unrelated to either runtime. A fair
> cross-language comparison needs both re-run under identical pacing.

> **A note on method.** Frame-time percentiles are deliberately not published:
> `time.Now()` on Windows has roughly millisecond granularity, which is coarser
> than a single frame's work in this test. Wall time across 3,600 frames is
> robust to that. The GC pause histogram from `runtime/metrics` uses the same clock:
> pauses shorter than one step land in its lowest bucket, so read that bucket as
> "too short to measure", not as a duration. `MemStats.GCCPUFraction` is also excluded — it
> is cumulative since process start and cannot be read per-scenario.
