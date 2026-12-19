# ✦ Raifox: Season One — Official Web Guide ✦

> **Modern interactive knowledge base for players of the Raifox: Season One server.**  
> Complete handbook covering all rules, 4 playable races, city mechanics, bosses, marriage, economy, events, city raids, and 56 server commands (`23` topics, `301` subtopics in a clean single-page layout — in **English** by default with an instant **English / Ukrainian** language switcher).

The website is built as a completely self-contained [`index.html`](index.html) file with zero external dependencies, optimized for reading as an online wiki/docs site and ready to host on **GitHub Pages**.

---

## 🧭 Guide Architecture & Features

### 1. Single-Page Topic View & Navigation (Sidebar, Breadcrumbs & Jumpers)
- **Each topic is one readable article**: instead of dozens of tiny in-game book pages, each topic is presented on a single clean page with structured paragraphs, bullet lists, and highlighted callouts (`✦`).
- **Subtopic Jumper & Sticky TOC**:
  - Directly below each topic header is a compact **`🧭 Subtopic Jumper`** bar with quick jump pills to every subtopic (`#topic-X/sec-...`).
  - On wide screens, a sticky **“📑 Section Subtopics”** table of contents appears on the right and highlights the active section as you scroll.
- **Left Sidebar**:
  - Instant topic filter input (`Filter topics...`).
  - Structured chapter tree: all **4 parts** and **23 topics** (from `1. Introduction & Overview` to `22. Server Command List` and `23. City Raid`) with subtopic count badges (e.g., `28 sec.`).
- **Breadcrumbs** at the top show the current part and topic.
- **Previous / Next topic cards** at the bottom allow quick sequential reading (`« Previous topic` / `Next topic »`).
- **Mobile responsive**: on small screens the sidebar collapses into the `☰ Topics menu` button.

### 2. Interactive Content Features
- 📋 **One-Click Command Copying**:
  - Every server command in the text (e.g., `/faction`, `/fspawnpoint`, `/bounty`, `/marry tp`) renders as an interactive chip.
  - Click any command chip to copy it straight to your clipboard with a `✓ Copied: /command` toast notification.
- 🔗 **Direct Subtopic Permalinks**: each section includes a `🔗` button to copy a direct link like `#topic-2/sec-2-10` that opens and scrolls straight to that subtopic.
- 📍 **Capital Coordinates**:
  - Race capital spawn coordinates (e.g., `📍 (-5000, -5000)`) are highlighted as badges for fast navigation.
- 🎨 **Minecraft Color Styling**:
  - Classic formatting colors (`§6` gold, `§a` green, `§c` red, `§e` yellow, etc.) automatically adapt to dark, parchment, and light themes.

### 3. Quick Header Tools
- 🌐 **Language Switcher (`EN | УКР`)**:
  - Opens in **English** by default (or respects `?lang=en` / `?lang=uk` query parameters and saves manual picks in `localStorage`).
  - Instantly switches all 23 topics (301 subtopics), sidebar, search index, 56 commands, faction comparison cards, modals, and UI labels between **English** and **Ukrainian** without leaving your current topic.
- 🔍 **Global Search (<kbd>Ctrl + K</kbd> or <kbd>/</kbd>)**:
  - Searches keywords, mechanics, and commands across all 301 subtopics in the active language, with chapter filter pills across all 4 parts.
  - Clicking a search result opens that topic and scrolls straight to the matching subtopic.
- ⌘ **Server Command Reference (`⌘ Commands`)**:
  - Lists **56 server commands** grouped into 7 categories: *Factions*, *Power & Leader*, *Economy & Residences*, *Marriage*, *Prison & Bounty*, *Bosses & Relics*, and *Admin & Events*.
  - Includes command descriptions, aliases, category filters, and one-click copy buttons.
- 🛡️ **4 Races Comparison (`🛡️ Factions`)**:
  - Quick comparison matrix for **Elves** (bows, homing shots, 7 special off-hand arrows, stealth, farming), **Dwarves** (`3x3` rock drill & Vein Miner, boomerang axe, homing crossbow rockets, golden set bonus, smithing), **Kitsune** (`20%` dodge, `/fox` morph, dual swords `+56.25%` speed & Shadow Step, berries, pickpocketing), and **Fallen** (`+2` armor & attack, Wither inversion, shield bash, Sculk Guardians, undead diet, spawner mining).
- ⭐ **Bookmarks**:
  - Click `⭐` on any subtopic to save it in browser `localStorage` and revisit it anytime via **Bookmarks**.
- 🎨 **Theme Selector**:
  - 🌙 **Dark** — high-contrast dark mode (default).
  - 📜 **Parchment** — warm RPG parchment palette.
  - ☀️ **Light** — clean light documentation mode.

---

## 📚 Table of Contents (4 Parts, 23 Topics)

- **Part I: Factions & Races**: `1. Introduction & Overview` · `2. Elves & Arrows` · `3. Dwarf Craftsmen` · `4. Kitsune Predators` · `5. Fallen & Darkness`
- **Part II: Power & City**: `6. Chat Channels` · `7. Power, Peace & War` · `8. City Professions` · `9. Treasury & Cores` · `10. City Claiming` · `23. City Raid`
- **Part III: World & Economy**: `11. City Industry` · `12. Daily Mega-Bosses` · `13. Weekly Dragon` · `14. Dragon Egg` · `15. Player Shops`
- **Part IV: Laws & Mechanics**: `16. Useful Mechanics` · `17. Marriage System` · `18. Bounty & Hunting` · `19. Prison & Exile` · `20. City Level` · `21. Events & Modes` · `22. Server Command List`

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| <kbd>/</kbd> or <kbd>Ctrl</kbd> + <kbd>K</kbd> | Open global search |
| <kbd>Esc</kbd> | Close search or any open modal |

---

## 🚀 Deploying to GitHub Pages

1. **Upload Files to GitHub**:
   - Create or open your GitHub repository (e.g., `Raifox-SMP-mod-guide-website`).
   - Upload [`index.html`](index.html) and [`README.md`](README.md) to the repository root (`/`).
2. **Enable GitHub Pages**:
   - Open the repository on GitHub and go to **Settings**.
   - Select **Pages** in the left sidebar.
   - Under **Build and deployment**:
     - **Source**: choose `Deploy from a branch`.
     - **Branch**: choose `main` (or `master`) and `/ (root)`.
     - Click **Save**.
3. **Done!**  
   Within 1–2 minutes the guide will be live at:  
   `https://<your-username>.github.io/<repository-name>/`

---

## 🔄 Updating the Bilingual Guide

[`index.html`](index.html) stores both English and Ukrainian datasets directly inside its embedded script (`TOPIC_DOCS_BY_LANG`, `PARTS_DATA_BY_LANG`, `SEARCH_INDEX_BY_LANG`, `COMMANDS_DB_BY_LANG`, `FACTIONS_MODAL_BY_LANG`, and `UI_TEXT`) so the site stays 100% static and self-contained without a build backend:

- Edit either the `en` or `uk` data objects directly inside [`index.html`](index.html) (or keep both in sync whenever adding new topics or commands) and push the updated [`index.html`](index.html) to GitHub.
- *(Note: [`build_site.py`](build_site.py) was used to generate the earlier 22-topic single-language layout from [`GuideBookManager.java`](src/main/java/raifox/season/one/book/GuideBookManager.java) and does not include Topic 23 or the bilingual dataset.)*
