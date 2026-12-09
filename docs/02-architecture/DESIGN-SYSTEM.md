# Design System

Status: DRAFT  \
Owner: TPM  \
Version: 0.1  \
Last reviewed: 2026-12-09

## 1. Purpose and Scope

This document defines the visual design rules for the internal CRM web application.

Scope:

- Visual tokens (colors and typography) for UI consistency.
- Usage rules that keep screens readable and predictable.
- Status color pairing rules for conveying state.

Out of scope:

- Dark theme. Light theme only is in scope for now; dark theme is a later, separate decision.
- Component library selection and detailed component specs (pending the technology stack decision).
- Spacing, layout, and component-level tokens (explicitly left as open decisions).

## 2. Design Tokens

Tokens are framework-neutral and intended to be implemented as CSS custom properties.

Rules:

- Components must use token names, never hard-coded hex values.
- Do not add, rename, or modify color tokens without TPM approval and a version bump (see Open Decisions and Change Process).

### 2.1 Color Tokens (Light Theme)

#### 2.1.1 Core UI Colors

| Token | Value | Purpose |
|---|---|---|
| `primary` | `#0063FF` | Primary action color (buttons, active states, key highlights). |
| `primary-hover` | `#0052D9` | Hover state for primary actions. |
| `primary-pressed` | `#0043B3` | Pressed/active state for primary actions. |
| `primary-subtle` | `#E6F0FF` | Subtle primary background (e.g., selected rows, callouts). |
| `primary-subtle-border` | `#B3D1FF` | Border for subtle primary surfaces (e.g., selected outlines). |
| `primary-on-subtle` | `#003C99` | Foreground text/icon color on `primary-subtle` surfaces. |
| `on-primary` | `#FFFFFF` | Foreground text/icon color on `primary` surfaces. |
| `text` | `#0F172A` | Default body text on light backgrounds. |
| `text-secondary` | `#475569` | Secondary text (helper text, secondary metadata). |
| `text-muted` | `#64748B` | Muted/tertiary text (less prominent metadata). |
| `background` | `#F8FAFC` | Application background (page canvas). |
| `surface` | `#FFFFFF` | Card/panel/table surface background. |
| `border` | `#E2E8F0` | Default borders and dividers. |
| `border-strong` | `#CBD5E1` | Emphasized borders and separators. |
| `focus-ring` | `#0063FF` | Visible keyboard focus outline/ring. |

#### 2.1.2 Status Pair Tokens (Background / Text)

These are used together (background + text) for chips, badges, callouts, and inline status presentation.

| Token | Background | Text | Purpose |
|---|---:|---:|---|
| `success` | `#DCFCE7` | `#166534` | Positive completion/healthy state. |
| `warning` | `#FEF3C7` | `#92400E` | Needs attention / potential issue / pending risk. |
| `danger` | `#FEE2E2` | `#991B1B` | Error / failure / destructive / negative outcome. |
| `info` | `#E0F2FE` | `#075985` | Informational / neutral update / in-progress context. |
| `neutral` | `#F1F5F9` | `#334155` | Default non-emphasis state. |

#### 2.1.3 Strong Status Colors

Strong status colors are used for icons, small accents, and emphasis where a solid fill is required.

| Token | Value | Purpose |
|---|---|---|
| `success` | `#16A34A` | Strong success accent (icons, small emphasis). |
| `warning` | `#D97706` | Strong warning accent (icons, small emphasis). |
| `danger` | `#DC2626` | Strong danger accent (icons, small emphasis). |
| `info` | `#0284C7` | Strong info accent (icons, small emphasis). |
| `neutral` | `#64748B` | Strong neutral accent (icons, subtle emphasis). |

### 2.2 Token Naming and CSS Custom Properties

Implement tokens as CSS custom properties under `:root` (or an equivalent global theme layer):

```css
:root {
  /* Core UI */
  --primary: #0063FF;
  --primary-hover: #0052D9;
  --primary-pressed: #0043B3;
  --primary-subtle: #E6F0FF;
  --primary-subtle-border: #B3D1FF;
  --primary-on-subtle: #003C99;
  --on-primary: #FFFFFF;

  --text: #0F172A;
  --text-secondary: #475569;
  --text-muted: #64748B;
  --background: #F8FAFC;
  --surface: #FFFFFF;
  --border: #E2E8F0;
  --border-strong: #CBD5E1;
  --focus-ring: #0063FF;

  /* Status pairs (background/text) */
  --success-bg: #DCFCE7;
  --success-text: #166534;
  --warning-bg: #FEF3C7;
  --warning-text: #92400E;
  --danger-bg: #FEE2E2;
  --danger-text: #991B1B;
  --info-bg: #E0F2FE;
  --info-text: #075985;
  --neutral-bg: #F1F5F9;
  --neutral-text: #334155;

  /* Strong status */
  --success-strong: #16A34A;
  --warning-strong: #D97706;
  --danger-strong: #DC2626;
  --info-strong: #0284C7;
  --neutral-strong: #64748B;
}
```

Note: The CSS variable naming above is an implementation suggestion; token names and values are authoritative in this document.

## 3. Status Mapping

Statuses should be represented using the status pair tokens (background/text) wherever possible.

If a module’s status list is not explicitly defined in an approved or draft spec, it is listed below as **to be confirmed by the module spec** (do not invent stage names).

| Domain | Status list source | Status → Pair token mapping |
|---|---|---|
| Lead stages | To be confirmed by the module spec | To be confirmed by the module spec |
| Won / Lost | Mentioned in [BRD](../01-product/BRD.md) | `Won` → `success`; `Lost` → `danger` |
| Quotation statuses | To be confirmed by the module spec | To be confirmed by the module spec |
| Invoice statuses | Defined in [BRD](../01-product/BRD.md) (`Draft`, `Sent`, `Paid`, `Cancelled`) | `Draft` → `neutral`; `Sent` → `info`; `Paid` → `success`; `Cancelled` → `danger` |
| Candidate stages | To be confirmed by the module spec | To be confirmed by the module spec |

## 4. Usage Rules

- One primary button per screen (primary action only).
- Status must never be shown by color alone; always include a text label.
- Danger color is only for destructive actions and error states.
- Components use token names (or token-derived CSS custom properties), never hard-coded hex values.

## 5. Accessibility

Minimum requirements:

- Contrast: at least **4.5:1** for normal text.
- Visible keyboard focus on every interactive element.
- Form errors must be shown with text, not only color.

Approval gate:

- All text/background pairs must be verified with a contrast check before this document is approved.

## 6. Typography

Typography tokens are framework-neutral and intended to be implemented as CSS custom properties.

### 6.1 Typography Tokens

| Token | Value | Purpose |
|---|---|---|
| `font-family-sans` | `"Inter", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif` | Default UI font for the CRM web app. |
| `font-family-mono` | `ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace` | Code/IDs/technical text where monospaced alignment helps. |
| `font-size-xs` / `line-height-xs` | `12px` / `16px` | Minimum readable UI text; use sparingly (fine print only). |
| `font-size-sm` / `line-height-sm` | `14px` / `20px` | Default body, tables, labels, and buttons. |
| `font-size-base` / `line-height-base` | `16px` / `24px` | Standard paragraph text and dense reading content. |
| `font-size-lg` / `line-height-lg` | `18px` / `28px` | Section headers and prominent text blocks. |
| `font-size-xl` / `line-height-xl` | `20px` / `28px` | Page subheadings and key summary values. |
| `font-size-2xl` / `line-height-2xl` | `24px` / `32px` | Page headings (moderate). |
| `font-size-3xl` / `line-height-3xl` | `30px` / `36px` | Top-level headings (sparse use). |
| `font-weight-regular` | `400` | Default body and general UI text. |
| `font-weight-medium` | `500` | Emphasis for labels and controls without over-weighting. |
| `font-weight-semibold` | `600` | Headlines and strong emphasis. |

Constraints:

- No other weights beyond 400/500/600.
- Minimum text size is 12px.
- Mobile inputs must use at least 16px font size to avoid unwanted zoom behavior.

### 6.2 Typography Rules

- Money uses tabular numbers and right alignment.
- INR formatting uses `₹` and Indian digit grouping (e.g., `₹ 12,34,567.89`).
- Use sentence case for UI labels and headings.
- Inter must be self-hosted.
- PDF generation must embed a font that supports `₹` (to be verified in the invoice phase).

### 6.3 Spacing, Layout, and Components (Open)

Spacing, layout tokens, and component-level design guidance remain **OPEN DECISIONS** pending the frontend and component-library choice in the technology stack ADR.

Do not select a component library in this document.

## 7. Framework-Neutral Token Consumption

Tokens are defined here in a framework-neutral form and should be consumable by any frontend stack (e.g., plain CSS, CSS-in-JS, Tailwind configuration, design token build pipelines).

Minimum requirement:

- Product code and styles must reference token names (or the approved CSS custom property names that mirror them), not raw hex values.

## 8. Open Decisions and Change Process

Open decisions:

- Component library choice and component specifications (see [ADR-001](ADR-001-technology-stack.md)).
- Spacing and layout token scales.
- Dark theme (explicitly out of scope for this version).

Change process:

- Any new color or token requires TPM approval.
- Any approved change requires a version bump of this document.

