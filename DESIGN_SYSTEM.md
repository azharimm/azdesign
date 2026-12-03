# Az Design System — Multi-Brand Airbnb-Inspired UI Kit

* **Lokasi:** `/data/OpenBot/Shared/az-design-system/`
* **Preview Interaktif:** [index.html](file:///data/OpenBot/Shared/az-design-system/index.html)
* **Token CSS:** [tokens.css](file:///data/OpenBot/Shared/az-design-system/tokens.css)
* **Komponen Primitif CSS:** [components.css](file:///data/OpenBot/Shared/az-design-system/components.css)

---

## 1. Konsep Utama: Komponen Identik, Warna Per Produk

Agar semua aplikasi (`MarkSync.md`, `AzVault`, `AzPDF`, dan app berikutnya) terasa satu keluarga dengan nuansa bersih dan ramah ala **Airbnb**, arsitektur sistem dibagi menjadi dua lapisan:

1. **Lapisan Tetap (Shared Anatomy & Neutral Surfaces):**
   - **Tipografi:** `Plus Jakarta Sans` (UI) + `JetBrains Mono` (`tabular-nums` untuk kode, timer, jumlah halaman, token).
   - **Permukaan Netral:** Putih bersih `#FFFFFF` (`--ds-bg`), kanvas lembut `#F7F7F7` (`--ds-bg-subtle`), teks kontras `#222222` (`--ds-ink`), sekunder `#6A6A6A` (`--ds-ink-muted`), border tipis `#EBEBEB` / `#DDDDDD`.
   - **Geometri & Shadow:** Radius terukur (`8px`, `12px`, `16px`, `24px`, `9999px` pill), bayangan lembut terdifusi, dan penekanan tombol `scale(0.975)` saat ditekan.
   - **Pola Khas Airbnb:** Segmented Pill Bar (search/command bar), Category Icon Rail bergaris bawah aktif, tombol pill penuh untuk aksi utama, dan dialog dengan ruang napas lega + sticky footer.

2. **Lapisan Brand (`data-brand="..."`):**
   - Cukup mengganti **6 token aksen** (`--ds-accent`, `--ds-accent-hover`, `--ds-accent-active`, `--ds-accent-ink`, `--ds-accent-soft`, `--ds-accent-border`):

| Aplikasi | `data-brand` | Light Accent | Dark Accent | Nuansa |
| :--- | :--- | :--- | :--- | :--- |
| **Airbnb Reference** | `airbnb` | `#FF385C` | `#FF4D6D` | Rausch Coral (Default) |
| **MarkSync.md** | `marksync` | `#059669` | `#10B981` | Collaborative Emerald |
| **AzVault** | `azvault` | `#0F766E` | `#14B8A6` | Precision Vault Teal |
| **AzPDF** | `azpdf` | `#DC2626` | `#EF4444` | Archival Vermilion |

---

## 2. Cara Pakai di Proyek React + Tailwind CSS v4 + shadcn/ui

Karena `tokens.css` sudah memetakan token ke variabel standar **shadcn/ui** (`--primary`, `--background`, `--card`, `--border`, `--ring`, dll.):

1. Salin `tokens.css` ke `src/styles/tokens.css` (atau import langsung dari paket shared jika memakai monorepo).
2. Di `index.html` aplikasi masing-masing, pasang atribut brand:
   ```html
   <html lang="id" data-brand="azpdf" data-theme="light">
   ```
3. Di CSS utama Tailwind v4 (`src/index.css`), jembatan `@theme inline` cukup ditulis sekali:
   ```css
   @import "tailwindcss";
   @import "./tokens.css";

   @theme inline {
     --color-background: var(--background);
     --color-foreground: var(--foreground);
     --color-primary: var(--primary);
     --color-primary-foreground: var(--primary-foreground);
     --color-card: var(--card);
     --color-border: var(--border);
     --color-ring: var(--ring);
     --font-sans: var(--ds-font-sans);
     --font-mono: var(--ds-font-mono);
   }
   ```
4. Semua komponen React (`Button`, `Card`, `Input`, `Badge`, `Dialog`, `SegmentedControl`, `CategoryRail`) cukup menggunakan kelas semantik (`bg-primary text-primary-foreground`, `bg-card border-border`, atau kelas `.ds-*` dari `components.css`) **tanpa satu pun hex warna hardcoded**.

---

## 3. Daftar Komponen shadcn/ui yang Sudah Tersedia

Seluruh komponen di [components.css](file:///data/OpenBot/Shared/az-design-system/components.css) dan [index.html](file:///data/OpenBot/Shared/az-design-system/index.html) mengikuti katalog **shadcn/ui** dengan gaya Airbnb:

- **Form & Input:** `Button`, `Button Group`, `Toggle` / `Toggle Group`, `Input`, `Input Group` (prefix/suffix addon), `Input OTP` (6 digit), `Textarea`, `Checkbox`, `Radio Group` (termasuk Radio Card), `Select`, `Switch`, `Slider`, `Calendar` / `Date Picker`, `Field` & `Label`, `Kbd`.
- **Layout & Navigation:** `Accordion`, `Breadcrumb`, `Sidebar Nav Item`, `Tabs` (Category Icon Rail & Segmented Pill), `Separator`, `Pagination`.
- **Overlays & Menus:** `Dialog` (Modal), `Alert Dialog`, `Sheet` (Slide-over Drawer), `Dropdown Menu`, `Popover`, `Tooltip`, `Command` (`cmdk`).
- **Feedback & Data Display:** `Alert`, `Toast`, `Progress`, `Spinner`, `Skeleton`, `Badge`, `Empty`, `Avatar` & `Avatar Stack`, `Card`, `Table` / `Data Table`.

---

## 4. Menambah App Baru di Masa Depan

Untuk aplikasi ke-4, ke-5, dst., tidak perlu membuat ulang tombol, form, card, atau modal. Cukup tambahkan 1 blok preset warna baru di `tokens.css`:

```css
[data-brand="app-baru"] {
  --ds-accent: #4F46E5;
  --ds-accent-hover: #4338CA;
  --ds-accent-active: #3730A3;
  --ds-accent-ink: #FFFFFF;
  --ds-accent-soft: #EEF2FF;
  --ds-accent-soft-ink: #3730A3;
  --ds-accent-border: #C7D2FE;
  --ds-accent-ring: rgba(79, 70, 229, 0.22);
}
```
