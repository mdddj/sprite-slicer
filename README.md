# sprite-slicer

`sprite-slicer` 是一个面向 2D 游戏素材流程的 Rust crate，既能作为命令行工具使用，也能作为库嵌入到你自己的工具链中。

它适合处理这些场景：

- 把规则 sprite sheet 按网格切成单帧
- 从透明背景图中自动检测单帧
- 按动作把帧重新分组
- 去除黑色背景并转透明 PNG
- 把一组帧统一到同一画布和锚点
- 导出 GIF 预览动画

## 特性

- 同时提供 `CLI` 和 `library API`
- 支持规则网格切图和透明图自动检测
- 支持动作分组导出
- 支持背景去除和帧规范化
- 支持 GIF 预览导出
- 适合像素角色、怪物动画、JRPG sprite workflow

## 安装

作为库：

```bash
cargo add sprite-slicer
```

作为命令行工具：

```bash
cargo install sprite-slicer
```

## 作为库使用

公开入口包括：

- `slice_sheet`
- `detect_frames`
- `group_actions`
- `export_gif`
- `remove_background`
- `normalize_frames`

示例：

```rust
use std::path::PathBuf;

use sprite_slicer::{remove_background, RemoveBgOptions};

fn main() -> anyhow::Result<()> {
    let output = remove_background(RemoveBgOptions {
        input: PathBuf::from("sheet-black.png"),
        output: PathBuf::from("sheet-transparent.png"),
        bg_hex: "#000000".to_string(),
        threshold: 8,
        alpha_threshold: 0,
    })?;

    println!("removed {} pixels", output.removed_pixels);
    Ok(())
}
```

## 命令行用法

### 按网格切图

```bash
sprite-slicer slice \
  --input /path/to/sheet.png \
  --output ./out/slice \
  --frame-width 64 \
  --frame-height 64 \
  --columns 8 \
  --rows 6 \
  --skip-empty
```

输出：

- `frames/`
- `frames.toml`
- `index-map.txt`

### 从透明图自动检测单帧

```bash
sprite-slicer detect \
  --input /path/to/sheet-transparent.png \
  --output ./out/detect \
  --min-opaque-pixels 5000 \
  --padding 4 \
  --row-tolerance 28
```

这个模式更适合 AI 生成的 sprite sheet，因为它们通常不是严格规则网格。

### 按动作分组

动作配置示例：

```toml
[[actions]]
name = "idle"
frames = [0, 1, 2, 3]
```

执行：

```bash
sprite-slicer group \
  --manifest ./out/slice/frames.toml \
  --config ./examples/actions.toml \
  --output ./out/actions
```

### 导出 GIF 预览

```bash
sprite-slicer gif \
  --input ./out/actions/idle \
  --output ./out/previews/idle.gif \
  --fps 8 \
  --pad 4
```

### 去除黑色背景

```bash
sprite-slicer remove-bg \
  --input ./sheet-black.png \
  --output ./sheet-transparent.png \
  --bg-hex "#000000" \
  --threshold 8
```

这个命令只移除和外边界连通的背景区域，比“直接删除所有黑色像素”更安全，能尽量保住角色内部的黑色描边。

### 统一帧尺寸和锚点

```bash
sprite-slicer normalize \
  --input ./out/actions/idle \
  --output ./out/normalized/idle \
  --anchor-x center \
  --anchor-y bottom \
  --pad 4
```

大多数角色动画建议用 `center + bottom`，这样脚底位置更稳定，导入游戏后不容易上下抖动。

## 依赖

- `image`
- `gif`
- `serde`
- `toml`
- `clap`
- `anyhow`

## 发布

当前 crate 已经是 `lib + bin` 结构，并且已通过：

```bash
cargo test
cargo check
cargo package --allow-dirty
```

真正发布到 crates.io 只需要：

```bash
cargo login <your-crates-io-token>
cargo publish
```
