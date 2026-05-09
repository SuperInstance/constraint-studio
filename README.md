# Constraint Studio ⚒️

**See your constraints. Watch them break.**

Studio-quality visualization for constraint theory — hex lattices, drift curves, timeline views, and benchmark dashboards. Zero dependencies. One file.

![Constraint Studio](https://img.shields.io/badge/studio-quality-6366f1?style=flat-square) ![Zero Deps](https://img.shields.io/badge/zero%20deps-pure%20HTML%2FCSS%2FJS-22c55e?style=flat-square) ![Open Source](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

## Quick Start

```bash
# Just open it
open index.html
# or
python3 -m http.server 8000  # then http://localhost:8000
```

That's it. No build step, no npm, no dependencies.

## What's Inside

### 🔷 Hex Grid View (Tab 1)
Interactive SVG hex lattice showing Eisenstein integers as hexagonal cells.

- **49 Eisenstein integers** with |a|,|b| ≤ 4 (INT8 range)
- Color-coded: green (satisfied) → yellow (near boundary) → red (violated)
- Click any cell to inspect: norm, status, precision encodings
- Zoom (scroll) and pan (drag) the lattice
- Toggle precision views: E12, F32, F64, BF16
- Norm values displayed in each cell: N = a² - ab + b²

### 📊 Timeline View (Tab 2)
Gantt-chart style constraint violation timeline.

- 200 constraints × 200 iterations
- Red blocks mark violations
- Hover to inspect individual violations
- Live stats: violation count, rate, time span

### 🌊 Drift Analysis — The Narrows (Tab 3)
The precision boat race. Watch 4 numerical types sink under cumulative operations.

- **E12 (INT8):** sinks at ~42 iterations
- **BF16:** sinks at ~312 iterations  
- **F32:** sinks at ~8,741 iterations
- **F64:** survives (usually)
- Configurable: operation type, initial value, tolerance, iteration count
- Real-time animated drift curves with SVG
- Tolerance line shows exactly when each boat sinks

### ⚡ Benchmark Dashboard (Tab 4)
Real performance data from our CUDA constraint engine experiments.

- **CPU Scalar:** 0.5G ops/s
- **AVX-512:** 5G ops/s (all precisions)
- **CUDA INT8:** 341B constraints/s
- **Tensor Core:** 2.026× throughput multiplier
- **Multi-Core Scaling:** up to 10.9B tri/s at 16 threads
- Batch check simulator: run N constraint checks in-browser

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1-4` | Switch tabs |
| `T` | Toggle dark/light theme |
| `Space` | Run drift simulation |
| `+/-` | Zoom hex grid |
| Scroll | Zoom hex grid |

## Import Your Data

Load constraint sets from JSON using the ↓ button in the header. See `examples/` for format:

```json
{
  "name": "My Constraints",
  "integers": [{"a": 1, "b": 0, "norm": 1}],
  "constraints": [{"id": "c_001", "type": "norm_bound", "bound": 4}]
}
```

## Export

Click 📷 to export the current view as PNG.

## Design

Dark theme matching PLATO Studio — linear.app/VS Code quality:

- Background: `#0a0a0f`
- Cards: `#12121a` with `#1a1a2e` borders
- Accent: `#6366f1` (indigo)
- Success: `#22c55e`, Warning: `#eab308`, Error: `#ef4444`
- Smooth 200ms transitions
- Monospace for numbers, system sans-serif for labels

Light theme available via toggle.

## Architecture

- **44KB** single HTML file
- Pure HTML/CSS/JS — zero dependencies
- SVG-based charts (no canvas needed)
- `requestAnimationFrame` for animations
- CSS custom properties for theming
- Responsive layout

## Related Projects

- [eisenstein-c](https://github.com/SuperInstance/eisenstein-c) — C implementation of Eisenstein integer constraint checking
- [drift-analyzer](https://github.com/SuperInstance/drift-analyzer) — Numerical drift analysis tools
- [constraint-engine](https://github.com/SuperInstance) — CUDA constraint engine (private)

## License

MIT © [SuperInstance](https://github.com/SuperInstance)
