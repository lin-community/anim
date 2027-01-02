# anim

English | [简体中文](README.zh-CN.md)

Zero-dependency, pure-[Lin](https://github.com/linlang-dev/lin), deterministic animation library with `@NoGC` Robert Penner easing curves, scalar tweens, keyframe tracks, and multi-tween event timelines.

- **Pure Lin & portable**: zero dependencies, zero `unsafe`, zero `std.net` / `std.fs` / `std.time` imports — builds cleanly for native, `wasm32`, and `js`.
- **Deterministic**: driven strictly by caller-supplied `dtMs` (`F64`) with zero system clock access, using `core.math` (`F64`-only, `@file:NoGC`).
- **Allocation-conscious**: `easing.lin` is `@file:NoGC` with a `.rodata` `ALL_EASINGS: Slice[Easing]` table; `Track.Sample` uses `O(log N)` binary search; `Timeline` sorts out-of-order events with stable `O(N log N)` merge sort and advances an `O(1)` amortized event cursor.

## Installation

Add `anim` to `lin.toml` (requires Lin `>= 0.22.0`):

```toml
[dependencies]
"lin-community/anim" = ">=0.1.7"
```

## Quick Start

```lin
import anim

fun Example() {
	// 1. Easing curves (clamped to [0.0, 1.0]; NaN -> 0.0)
	let eased = anim.ApplyEasing(.CubicOut, 0.5)

	// 2. Scalar tween with Once / Loop / PingPong modes and optional delay
	var tw = match anim.Tween.FromConfig(anim.TweenConfig{
		from: 0.0
		to: 100.0
		durationMs: 400.0
		delayMs: 50.0
		easing: .QuadOut
		mode: .Once
	}) {
		.Ok(v) => v
		.Err(_) => return
	}
	let current = tw.Update(250.0)

	// 3. Keyframe track (strictly ascending timestamps, O(log N) lookup)
	let keys: List[anim.Keyframe] = [
		anim.Keyframe{ timeMs: 0.0; value: 0.0; easing: .Linear },
		anim.Keyframe{ timeMs: 500.0; value: 120.0; easing: .BackOut },
		anim.Keyframe{ timeMs: 1000.0; value: 80.0 },
	]
	match anim.Track.New(keys) {
		.Ok(track) => {
			_ = track.Sample(250.0)
		}
		.Err(_) => {}
	}

	// 4. Deterministic multi-tween + event timeline
	var tl = anim.Timeline.New()
	_ = tl.AddTween("fade", 0.0, tw)
	_ = tl.AddEvent(100.0, "half_in")
	_ = tl.AddEvent(300.0, "impact")
	let fired = tl.Update(350.0) // emits ["half_in", "impact"] once each
	_ = (eased, current, fired, tl.TimeMs(), tl.IsDone())
}
```

## API Overview

| Module | Key Symbols |
| :--- | :--- |
| `errors.lin` | `AnimErrorKind` (`BadKeys`, `InvalidConfig`), `AnimError` (`New`, `ToString`) |
| `easing.lin` (`@file:NoGC`) | `Easing` (all 13: `Linear`, `QuadIn/Out/InOut`, `CubicIn/Out/InOut`, `SineIn/Out/InOut`, `BackIn/Out/InOut`), `ALL_EASINGS: Slice[Easing]`, `ApplyEasing(e, t) -> F64` |
| `tween.lin` | `TweenMode` (`Once`, `Loop`, `PingPong`), `TweenConfig`, `Tween` (`New`, `FromConfig`, `SampleAt`, `Update`, `Seek`, `Reset`, `Value`, `Progress`, `ElapsedMs`, `IsDone`) |
| `track.lin` | `Keyframe` (`timeMs`, `value`, `easing` controls outgoing segment), `Track` (`New`, `Len`, `StartTimeMs`, `EndTimeMs`, `DurationMs`, `KeyAt`, `Sample`) |
| `timeline.lin` | `TimelineEvent`, `TimelineEntry`, `Timeline` (`New`, `AddTween`, `AddEvent`, `Update(dtMs) -> List[String]`, `Reset`, `TimeMs`, `IsDone`, `TweenCount`, `EventCount`, `ValueOf`, `ValueAt`) |

### Behavioral Notes

- **Out-of-range & invalid inputs**: `ApplyEasing` clamps `t <= 0.0` to exact `0.0`, `t >= 1.0` to exact `1.0`, and `NaN` to `0.0`. `Back*` curves intentionally overshoot outside `[0.0, 1.0]` for interior `t`.
- **Tween / Timeline stepping**: negative, `NaN`, or `±Inf` `dtMs` values are safely ignored so time never moves backward or becomes non-finite. `Loop` and `PingPong` fold active time modulo `durationMs` / `2 * durationMs` via `math.Floor` and never report `IsDone() == true`.
- **Event delivery**: events added out of order are stably sorted by ascending `timeMs` (ties preserve insertion order). A single large `dtMs` crossing multiple events emits every crossed event once in ascending order.
- **Validation**: `Tween.New` / `FromConfig` reject non-finite endpoints, `durationMs <= 0.0`, and `delayMs < 0.0` with `.InvalidConfig`. `Track.New` rejects empty lists, non-finite times/values, and unsorted or duplicate timestamps with `.BadKeys`. `Timeline.AddTween` / `AddEvent` reject negative or non-finite timestamps with `.InvalidConfig`.

## Performance Baselines

Measured with `lin bench --opt speed --samples 3 --time 150ms .` on `Lin 0.22.0` (`aarch64-macos`, `v0.1.8`, `0 unsafe`, `0 FFI`):

| Benchmark | Median | Mean | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchEasingAll13` (8 × 13 curves) | `3.5 us` | `3.5 us` | `0 B` | `0` |
| `BenchTrackSample` (256 binary-search samples / 64 keys) | `11.1 us` | `11.1 us` | `0 B` | `0` |
| `BenchTimelineUpdate` (setup 8 tweens + 16 events + 100 updates) | `57.9 us` | `58.5 us` | `7.8 KB` | `172` |
| `BenchTweenStep10k` (10,000 `CubicInOut` PingPong steps) | `951.8 us` | `946.8 us` | `0 B` | `0` |

`BenchTimelineUpdate` measures full construction (`Timeline.New`, 8 tween names, 16 event names) plus 100 calls to `Update(8.0)` returning `List[String]`, so all allocations come from timeline setup and per-frame `List[String]` return headers.

## Known Limitations

- No custom cubic-bezier curves (`cubic-bezier(x1, y1, x2, y2)`).
- No physics-based spring dampers or critically damped smoothing solvers.
- `Timeline` drives scalar `Tween` values only; skeletal/bone animation and hierarchical scene graphs are out of scope.
- `Timeline.Update(dtMs)` returns a fresh `List[String]` on every call to preserve the exact API contract.

## Development

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target x86_64-windows .
lin check --deny-warnings --target wasm32-wasi .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed --samples 3 --time 150ms .
```

## License

[Apache-2.0](LICENSE)
