# anim

[English](README.md) | 简体中文

零依赖、纯 [Lin](https://github.com/linlang-dev/lin)、确定性的动画基础库，提供 `@NoGC` Robert Penner 缓动函数、标量补间 `Tween`、关键帧轨道 `Track` 以及多补间事件时间线 `Timeline`。

- **纯 Lin 且跨平台可移植**：零第三方依赖、零 `unsafe`、不导入 `std.net` / `std.fs` / `std.time`，可直编 Native、`wasm32` 与 `js`。
- **严格确定性**：完全由调用方传入的 `dtMs`（`F64`）驱动，零系统时钟依赖，底层复用 `@file:NoGC` 的 `core.math`（`F64`-only）。
- **低分配设计**：`easing.lin` 整文件标记 `@file:NoGC`，内置 `.rodata` 常量切片 `ALL_EASINGS`；`Track.Sample` 采用 `O(log N)` 二分查找；`Timeline` 对乱序事件使用稳定 `O(N log N)` 归并排序并维护均摊 `O(1)` 的触发游标。

## 安装

在 `lin.toml` 中添加依赖（要求 Lin `>= 0.22.0`）：

```toml
[dependencies]
"lin-community/anim" = ">=0.1.7"
```

## 快速开始

```lin
import anim

fun Example() {
	// 1. 缓动函数（输入越界自动 clamp 到 [0.0, 1.0]；NaN 返回 0.0）
	let eased = anim.ApplyEasing(.CubicOut, 0.5)

	// 2. 支持 Once / Loop / PingPong 与延迟的标量补间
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

	// 3. 关键帧轨道（时间戳严格递增，O(log N) 二分采样）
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

	// 4. 确定性多补间与事件时间线
	var tl = anim.Timeline.New()
	_ = tl.AddTween("fade", 0.0, tw)
	_ = tl.AddEvent(100.0, "half_in")
	_ = tl.AddEvent(300.0, "impact")
	let fired = tl.Update(350.0) // 单步跨越多事件时按升序各触发一次
	_ = (eased, current, fired, tl.TimeMs(), tl.IsDone())
}
```

## API 概览

| 模块 | 主要导出符号 |
| :--- | :--- |
| `errors.lin` | `AnimErrorKind`（`BadKeys`、`InvalidConfig`）、`AnimError`（`New`、`ToString`） |
| `easing.lin`（`@file:NoGC`） | `Easing`（全部 13 种：`Linear`、`QuadIn/Out/InOut`、`CubicIn/Out/InOut`、`SineIn/Out/InOut`、`BackIn/Out/InOut`）、`ALL_EASINGS: Slice[Easing]`、`ApplyEasing(e, t) -> F64` |
| `tween.lin` | `TweenMode`（`Once`、`Loop`、`PingPong`）、`TweenConfig`、`Tween`（`New`、`FromConfig`、`SampleAt`、`Update`、`Seek`、`Reset`、`Value`、`Progress`、`ElapsedMs`、`IsDone`） |
| `track.lin` | `Keyframe`（`easing` 作用于当前关键帧到下一帧的区间）、`Track`（`New`、`Len`、`StartTimeMs`、`EndTimeMs`、`DurationMs`、`KeyAt`、`Sample`） |
| `timeline.lin` | `TimelineEvent`、`TimelineEntry`、`Timeline`（`New`、`AddTween`、`AddEvent`、`Update(dtMs) -> List[String]`、`Reset`、`TimeMs`、`IsDone`、`TweenCount`、`EventCount`、`ValueOf`、`ValueAt`） |

### 关键语义

- **越界与端点精度**：`ApplyEasing` 在 `t <= 0.0` 时精确返回 `0.0`，`t >= 1.0` 时精确返回 `1.0`，`NaN` 安全映射为 `0.0`；`Back*` 曲线在区间内部按定义产生回弹过冲。
- **非法步长防护**：`Tween` 与 `Timeline` 会安全忽略负数、`NaN` 和 `±Inf` 的 `dtMs`，保证时间不会倒退或污染为非有限值。`Loop` 与 `PingPong` 使用 `math.Floor` 对周期取模折返，且 `IsDone()` 恒为 `false`。
- **事件顺序与单次触发**：乱序插入的事件会按 `timeMs` 升序稳定排序（相同时间戳保留插入顺序）；单次大步 `dtMs` 跨越多个事件时，按升序逐一返回且每个事件仅触发一次。
- **参数校验**：`Tween.New` / `FromConfig` 对非有限端点、`durationMs <= 0.0` 或 `delayMs < 0.0` 返回 `.InvalidConfig`；`Track.New` 对空列表、非有限时间/数值、乱序或重复时间戳返回 `.BadKeys`；`Timeline.AddTween` / `AddEvent` 对负数或非有限时间返回 `.InvalidConfig`。

## 性能基线（Performance Baselines）

实测命令：`lin bench --opt speed --samples 3 --time 150ms .`，环境：`Lin 0.22.0 | aarch64-macos`（`v0.1.8`，`0 unsafe`，`0 FFI`）：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: |
| `BenchEasingAll13`（8 × 13 条缓动） | `3.5 us` | `3.5 us` | `0 B` | `0` |
| `BenchTrackSample`（64 关键帧 256 次二分采样） | `11.1 us` | `11.1 us` | `0 B` | `0` |
| `BenchTimelineUpdate`（创建 8 补间 + 16 事件 + 100 步更新） | `57.9 us` | `58.5 us` | `7.8 KB` | `172` |
| `BenchTweenStep10k`（10,000 步 `CubicInOut` PingPong） | `951.8 us` | `946.8 us` | `0 B` | `0` |

`BenchTimelineUpdate` 覆盖了完整建构（`Timeline.New`、8 个补间名、16 个事件名）以及 100 次返回 `List[String]` 的 `Update(8.0)` 调用，所有分配均来自初始化与每帧返回的 `List[String]` 头结构。

## 已知限制（Known Limitations）

- 暂不支持自定义三次贝塞尔曲线（`cubic-bezier`）。
- 暂不包含物理弹簧（spring）或临界阻尼器。
- `Timeline` 仅调度标量 `Tween`，不包含骨骼动画与层级场景图。
- 为保持既定 API 签名，`Timeline.Update(dtMs)` 每次调用都会返回新的 `List[String]`。

## 本地开发与验证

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

## 许可证

[Apache-2.0](LICENSE)
