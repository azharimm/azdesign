# azdesign

Airbnb-inspired multi-brand design system & **shadcn/ui** component kit for **MarkSync.md**, **AzVault**, **AzPDF**, and future apps. Every application shares the same component anatomy, typography, spacing, and neutral surfaces — only the brand accent palette swaps via `data-brand`.

## Screenshots

### Overview & Foundations (Airbnb Rausch — Light Mode)
![Overview and Foundations in Light Mode](screenshots/overview-light.png)

### Shared shadcn/ui Component Catalog (MarkSync Emerald)
![shadcn/ui Component Catalog in MarkSync Emerald](screenshots/components-shadcn.png)

### 3 Apps Side-by-Side (Dark Mode — MarkSync, AzVault, AzPDF)
![Three Apps Side-by-Side in Dark Mode](screenshots/multi-brand-dark.png)

## Brand Presets

| App | `data-brand` | Light Accent | Dark Accent |
| :--- | :--- | :--- | :--- |
| **Airbnb Reference** | `airbnb` | `#FF385C` | `#FF4D6D` |
| **MarkSync.md** | `marksync` | `#059669` | `#10B981` |
| **AzVault** | `azvault` | `#0F766E` | `#14B8A6` |
| **AzPDF** | `azpdf` | `#DC2626` | `#EF4444` |

## Files

- `index.html` — Interactive showcase, live brand/theme switcher, and shadcn/ui component catalog preview.
- `tokens.css` — Multi-brand semantic CSS tokens (`--ds-*`) with Light/Dark mode and shadcn/ui variable mapping (`--primary`, `--card`, `--border`, `--ring`).
- `components.css` — Shared Airbnb-inspired component primitives (buttons, input groups, OTP, slider, calendar, accordion, command palette, sheet, alert dialog, table, toast).
- `DESIGN_SYSTEM.md` — Architecture and Tailwind CSS v4 / shadcn/ui integration guide.
