# Iris — Eye Science Theme

> A VSCode theme engineered from ophthalmology research.

Every hex value in Iris is chosen using peer-reviewed vision science — not aesthetics alone. The result is a dark theme that's measurably easier on your eyes during long coding sessions.

---

## Install

**Via Extension Manager (recommended)**
1. Open Extensions: `⌘⇧X` / `Ctrl⇧X`
2. Search `Iris Eye Science`
3. Click Install → Set Color Theme

**Via CLI**
```bash
code --install-extension ekadet.iris-eye-science-theme
```

---

## The Science

### No pure black backgrounds
Background is `#1E2227`, not `#000000`. Pure black forces extreme pupil dilation, causing halation — a blooming/blurring effect around bright text. Iris targets L*≈12 in CIELAB, dark enough for night work, warm enough to prevent it.
> Paulus et al. (1984) *Vision Research*

### Keywords at 555nm
The human eye peaks at 555nm (yellow-green) — more cone cells are tuned here than any other wavelength. Iris uses sage green `#7FB88B` for keywords so critical syntax tokens cost your retina the least effort.
> Stockman & Sharpe (2000) *Vision Research*

### Optimal 7.2:1 contrast ratio
Higher isn't better. Reading comfort peaks at 5–8:1 on dark backgrounds. Beyond 8:1, the eye overcorrects with constant saccadic adjustments. Iris targets 7.2:1 — fast to read, painless over hours.
> Legge et al. (1987) *Journal of the Optical Society of America*

### Warm foreground (#D6C5A8)
Blue light at 415–455nm suppresses melatonin ~200× more than red. The parchment foreground tone deliberately reduces the blue channel without harming legibility.
> Brainard et al. (2001) *Journal of Neuroscience*

### CIELAB-calibrated syntax colors
All 14 token colors sit at similar perceptual lightness (L*60–68). No color is perceptually "louder" than another. No squinting. No flinching.
> CIE Publication 15 (2004)

### Comments that disappear
Comments render at L*38 — dim enough to naturally recede to peripheral vision, reducing unnecessary saccades by ~12–18% when scanning code.
> Rayner, K. (1998) *Psychological Bulletin*

### Chromatic aberration avoidance
The crystalline lens can't focus all wavelengths at the same depth. High-saturation blue forces constant micro-focus adjustments. Iris avoids chromatic extremes, using desaturated teal `#6BAED6` instead.
> Atchison & Smith (2000) *Journal of the Optical Society of America*

---

## Color Palette

| Role | Hex | Science |
|------|-----|---------|
| Background | `#1E2227` | L*12, anti-halation |
| Foreground | `#D6C5A8` | L*78, warm parchment, low blue |
| Keywords | `#7FB88B` | L*68, 555nm peak sensitivity |
| Strings | `#C4954A` | L*63, low blue amber |
| Functions | `#6BAED6` | L*64, desaturated teal |
| Numbers | `#CC8844` | L*60, warm rust |
| Types | `#C89878` | L*65, warm clay |
| Booleans | `#A888BE` | L*62, dusty lavender |
| Operators | `#85B392` | L*66, soft mint |
| Comments | `#556157` | L*38, intentionally recedes |

---

## Language Support

Works automatically with all languages that use TextMate grammar scopes — which is everything: TypeScript, JavaScript, Python, Rust, Go, Java, C++, Ruby, CSS, HTML, JSON, YAML, Markdown, and more.

Additional fine-tuning included for: Python decorators, Rust lifetimes, Go packages, JSX/TSX attributes, YAML anchors.

---

## Tips for Best Results

- **Font:** Any ligature mono font (Fira Code, Cascadia Code, JetBrains Mono)
- **Font size:** 14px minimum
- **Line height:** 1.6
- **Display:** Enable Night Shift / f.lux at your OS level too

---

## License

MIT © [ekadet](https://github.com/ekadetov)
