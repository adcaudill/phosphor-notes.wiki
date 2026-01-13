This guide defines the semantic color palettes for the application. The goal is to evoke the nostalgic glow of CRT monitors while maintaining modern accessibility, contrast, and elegance.

All colors are defined as CSS variables to allow instant theme switching via the Settings panel.

---

### **1. Core Palette: "Snow" (Default / White)**

*Inspiration: The crisp, paper-white phosphor of the Macintosh SE/30 and the Apple IIc monitor. Clean, minimal, typographic.*

**Design Philosophy:**
This is the "production" theme. It should feel like a premium printed page (Light Mode) or a clean slate (Dark Mode). It avoids strong tints, relying on grayscale and subtle opacity to create depth.

#### **Light Mode (The "Paper" Look)**

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#FFFFFF` | Main editor background (Pure White) |
| `--bg-sidebar` | `#F5F5F7` | Sidebar background (Apple Platinum Grey) |
| `--text-main` | `#1D1D1F` | Primary text (Almost Black, softer than #000) |
| `--text-muted` | `#86868B` | UI labels, dates, metadata |
| `--border` | `#E5E5E5` | Dividers and panels |
| `--accent` | `#0066CC` | Links and active states (Classic Aqua Blue) |
| `--accent-faint` | `#E1F0FF` | Selection highlights, hover states |
| `--cursor` | `#0066CC` | Editor caret color |

#### **Dark Mode (The "Slate" Look)**

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#1E1E1E` | Main editor background (Soft Charcoal) |
| `--bg-sidebar` | `#161616` | Sidebar background (Darker Matte) |
| `--text-main` | `#EAEAEA` | Primary text (Off-white) |
| `--text-muted` | `#7A7A7A` | UI labels, dates |
| `--border` | `#333333` | Dividers |
| `--accent` | `#4D9CFF` | Links (Brighter Blue for contrast) |
| `--accent-faint` | `#1A2C42` | Selection highlights |
| `--cursor` | `#FFFFFF` | Editor caret (Pure White) |

---

### **2. Variant Palette: "Amber"**

*Inspiration: The warm, persistent glow of VT220 terminals and early plasma displays. Cozy, low-strain, retro-futuristic.*

**Design Philosophy:**
Amber is famous for reducing eye strain. This palette replaces the sterile whites/greys with warm sepias and oranges. It should feel like a "Reading Mode."

#### **Light Mode (The "Parchment" Look)**

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#FDF6E3` | Solarized light cream background |
| `--bg-sidebar` | `#F4EBD4` | Slightly darker beige sidebar |
| `--text-main` | `#5C4B37` | Primary text (Dark Earthy Brown) |
| `--text-muted` | `#A69B8F` | Metadata |
| `--border` | `#E0D6C3` | Dividers |
| `--accent` | `#D97706` | Links (Burnt Orange/Amber) |
| `--accent-faint` | `#FDE68A` | Highlights (Pale Yellow) |
| `--cursor` | `#D97706` | Caret (Amber) |

#### **Dark Mode (The "Terminal" Look)**

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#181410` | Deep brown/black background |
| `--bg-sidebar` | `#120E0B` | Darker sidebar |
| `--text-main` | `#FFB000` | Primary text (The classic Amber Glow) |
| `--text-muted` | `#996A00` | Dimmed amber for metadata |
| `--border` | `#453010` | Dividers |
| `--accent` | `#FFCC00` | Links (Bright Gold) |
| `--accent-faint` | `#332200` | Selection highlights (Dark Amber) |
| `--cursor` | `#FFB000` | Caret (Block cursor recommended) |
| `--glow` | `0 0 8px rgba(255, 176, 0, 0.4)` | *Optional CSS text-shadow for headers* |

---

### **3. Variant Palette: "Phosphor Green"**

*Inspiration: The Apple II monitor, The Matrix, and IBM 5151. The quintessential "Hacker" aesthetic.*

**Design Philosophy:**
High contrast and distinct. Green is the most visible color to the human eye. This theme feels technical, precise, and digital.

#### **Light Mode (The "Mint" Look)**

*Note: Green text on white is hard to read. We invert the logic here—using dark green ink on mint paper.*

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#F0FAF5` | Very pale mint background |
| `--bg-sidebar` | `#E1F5EC` | Pale green sidebar |
| `--text-main` | `#10492E` | Primary text (Deep Forest Green) |
| `--text-muted` | `#689F86` | Metadata |
| `--border` | `#CCE8DB` | Dividers |
| `--accent` | `#059669` | Links (Emerald Green) |
| `--accent-faint` | `#D1FAE5` | Highlights |
| `--cursor` | `#059669` | Caret |

#### **Dark Mode (The "Mainframe" Look)**

| Variable | Hex Code | Usage |
| --- | --- | --- |
| `--bg-app` | `#0A140F` | Deep dark green/black (Not pure black) |
| `--bg-sidebar` | `#050A07` | Almost black sidebar |
| `--text-main` | `#22C55E` | Primary text (Standard Phosphor Green) |
| `--text-muted` | `#155E30` | Dimmed green |
| `--border` | `#143320` | Dividers |
| `--accent` | `#4ADE80` | Links (Bright Neon Green) |
| `--accent-faint` | `#062C15` | Selection highlights |
| `--cursor` | `#22C55E` | Caret |
| `--glow` | `0 0 8px rgba(34, 197, 94, 0.4)` | *Optional CSS text-shadow for headers* |

---

### **Implementation Guide (CSS Architecture)**

To implement this efficiently in React/Electron, define these variables in a `data-theme` attribute on the `<html>` or `<body>` tag.

```css
/* src/renderer/themes.css */

/* 1. Base Defaults (Layout & spacing doesn't change) */
:root {
  --font-ui: 'Inter', system-ui, sans-serif;
  --font-editor: 'JetBrains Mono', monospace;
  --radius-sm: 4px;
  --radius-md: 8px;
}

/* 2. Theme: SNOW (Default) */
[data-theme='snow-light'] {
  --bg-app: #FFFFFF;
  --bg-sidebar: #F5F5F7;
  --text-main: #1D1D1F;
  --text-muted: #86868B;
  --border: #E5E5E5;
  --accent: #0066CC;
  --accent-faint: #E1F0FF;
  --cursor: #0066CC;
}

[data-theme='snow-dark'] {
  --bg-app: #1E1E1E;
  --bg-sidebar: #161616;
  --text-main: #EAEAEA;
  --text-muted: #7A7A7A;
  --border: #333333;
  --accent: #4D9CFF;
  --accent-faint: #1A2C42;
  --cursor: #FFFFFF;
}

/* 3. Theme: AMBER */
[data-theme='amber-dark'] {
  --bg-app: #181410;
  --bg-sidebar: #120E0B;
  --text-main: #FFB000;
  --text-muted: #996A00;
  --border: #453010;
  --accent: #FFCC00;
  --accent-faint: #332200;
  --cursor: #FFB000;
  
  /* Add subtle CRT glow to headers in dark mode */
  --header-shadow: 0 0 10px rgba(255, 176, 0, 0.3); 
}

/* ... replicate for other themes */

```

### **Usage Rules**

1. **Never Use Pure Black (`#000000`)**: Even in dark mode, use very dark greys (`#161616`) or dark tinted blacks (`#0A140F` for green). Pure black causes "smearing" on OLED screens and feels unnatural compared to the "lit" black of a CRT.
2. **Semantic Mapping**: Never hardcode colors in your React components.
* ❌ `style={{ color: '#FFB000' }}`
* ✅ `style={{ color: 'var(--text-main)' }}`


3. **The "Glow" Effect**: Use sparingly. Only apply the `text-shadow` glow effect to **H1** and **H2** headers in the *Dark* variants of Amber and Green. Do not apply it to body text, as it ruins readability.
