# Auspicia Official Design System Reference

Extracted directly from the official specification files in `Auspicia Design System`.

---

## 1. Color Palette (Primitives 50–950)

### Primary (Vedic Gold / Bronze)
- `primary-50`:  `#F9F4EC`
- `primary-100`: `#F2E8D9`
- `primary-200`: `#E5D2B3`
- `primary-300`: `#D8BB8D`
- `primary-400`: `#CBA567`
- `primary-500`: `#C2954C` *(Base Brand Primary)*
- `primary-600`: `#A37A38`
- `primary-700`: `#7D5E2B`
- `primary-800`: `#57411E`
- `primary-900`: `#312511`
- `primary-950`: `#0B0804`

### Secondary (Deep Forest / Emerald)
- `secondary-50`:  `#E6FFF6`
- `secondary-100`: `#CDFEEC`
- `secondary-200`: `#9BFDD9`
- `secondary-300`: `#69FCC6`
- `secondary-400`: `#37FBB3`
- `secondary-500`: `#013220` *(Base Deep Forest)*
- `secondary-600` – `950`: `#000000`

### Neutral (Monochrome / Grayscale)
- `neutral-50`:  `#F3F2F2`
- `neutral-100`: `#E6E6E5`
- `neutral-200`: `#CECDCA`
- `neutral-300`: `#B5B3B0`
- `neutral-400`: `#9C9A96`
- `neutral-500`: `#65635F`
- `neutral-600`: `#4B4946`
- `neutral-700`: `#302F2E`
- `neutral-800`: `#161615`
- `neutral-900`: `#000000`
- `neutral-950`: `#000000`

### Status & Feedback Colors
- **Success**: `500`: `#5FCB2A` | `50`: `#EFFBEA` | `700`: `#377619`
- **Danger**:  `500`: `#E25534` | `50`: `#FCECE9` | `700`: `#9A2F16`
- **Warning**: `500`: `#E3A224` | `50`: `#FCF5E8` | `700`: `#8F6412`
- **Info**:    `500`: `#1C6AB6` | `50`: `#E9F2FC` | `700`: `#0E375E`

---

## 2. Typography System (Updated Official Hanken Grotesk Scale)

### Single Brand Typeface
- **Primary & Single Font Family**: `Hanken Grotesk`, sans-serif (used throughout the entire website for all Displays, Headings, Sub-headings, Body Text, and UI elements).
- **Google Fonts Import**:
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Hanken+Grotesk:ital,wght@0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,400;1,600;1,700&display=swap" rel="stylesheet" />
  ```

### Desktop Typography Scale
| Role | Specification Label | Font Family | Weight | Size | Line Height |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display Large** | `DISPLAY LARGE REGULAR - 128PX` | Hanken Grotesk | Regular (400) | `128px` | `1.0` |
| **Display H1** | `DISPLAY SEMI-BOLD - H1 - 60PX` | Hanken Grotesk | Semi-Bold (600) | `60px` | `1.08` |
| **Display H2** | `DISPLAY MEDIUM - H2 - 48PX` | Hanken Grotesk | Medium (500) | `48px` | `1.15` |
| **Display H3** | `DISPLAY REGULAR - H3 - 36PX` | Hanken Grotesk | Regular (400) | `36px` | `1.2` |
| **Display H4** | `DISPLAY REGULAR - H4 - 30PX` | Hanken Grotesk | Regular (400) | `30px` | `1.25` |
| **Text Large** | `TEXT LARGE - 24PX` / `LINK` | Hanken Grotesk | Regular (400) | `24px` | `1.4–1.5` |
| **Text Medium** | `TEXT MEDIUM - 20PX` / `LINK` | Hanken Grotesk | Regular (400) | `20px` | `1.5` |
| **Text Small** | `TEXT SMALL - 18PX` / `LINK` | Hanken Grotesk | Regular (400) | `18px` | `1.5` |
| **Text X-Small** | `TEXT X-SMALL - 14PX` / `LINK` | Hanken Grotesk | Regular (400) | `14px` | `1.5` |

### Mobile Typography Scale
| Role | Specification Label | Font Family | Weight | Size | Line Height |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display Large** | `DISPLAY LARGE REGULAR - 72PX` | Hanken Grotesk | Regular (400) | `72px` | `1.0` |
| **Display H1** | `DISPLAY SEMI-BOLD - H1 - 36PX` | Hanken Grotesk | Semi-Bold (600) | `36px` | `1.15` |
| **Display H2** | `DISPLAY BOLD - H2 - 30PX` | Hanken Grotesk | Bold (700) | `30px` | `1.2` |
| **Display H3** | `DISPLAY REGULAR - H3 - 24PX` | Hanken Grotesk | Regular (400) | `24px` | `1.25` |
| **Display H4** | `DISPLAY REGULAR - H4 - 20PX` | Hanken Grotesk | Regular (400) | `20px` | `1.3` |
| **Text Large** | `TEXT LARGE - 18PX` / `LINK` | Hanken Grotesk | Regular (400) | `18px` | `1.5` |
| **Text Medium** | `TEXT MEDIUM - 16PX` / `LINK` | Hanken Grotesk | Regular (400) | `16px` | `1.5` |
| **Text Small** | `TEXT SMALL - 16PX` / `LINK` | Hanken Grotesk | Regular (400) | `16px` | `1.5` |
| **Text X-Small** | `TEXT X-SMALL - 12PX` / `LINK` | Hanken Grotesk | Regular (400) | `12px` | `1.5` |

---

## 3. Icons
- **Icon Set**: Softies Mini-Iconset (`https://robbiepearce.com/softies/`)
- **Style**: Minimal, consistent geometric line-weight icons.
