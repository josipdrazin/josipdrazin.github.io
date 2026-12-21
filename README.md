# NPUI (NoProblemUserInterface), Browser Extensions and more

A zero-dependency, lightweight JavaScript UI widget library (`NPUI.js`) and multi-language declaration parser (`NPLangs.js`) built to run natively in modern browsers (WebExtensions) as well as legacy MSHTML/jN hosts.

This repository includes two developer sidebar extensions built on top of `NPUI`:
* **NPUI Code Outliner** — Filterable symbol outline, comment bookmark scanner, and persistent line pinner for GitHub, GitLab, raw files, and web editors.
* **NPUI JSON Inspector** — Interactive `TreeView` + `GridView` JSON explorer with live search highlighting, JSONPath copy, and automatic array-to-table conversion.
## More Projects
* **[Portable HTML Slideshow Builder](https://github.com/josipdrazin/html-slideshow-builder)** — Single-file offline HTML presentation compiler in Python with symbolic 2D grid layouts, Web Audio visualizer, and PDF/PPTX exports.
* **[jN Notepad++ UI Toolkit (`jn-npp-ui`)](https://github.com/josipdrazin/jn-npp-ui)** — ES3 widget toolkit, offline documentation viewer, and SketchPad plugin for Notepad++.

---

## Repository Structure

```text
├── core/
│   ├── NPUI.js                 # Zero-dependency UI widget library + Layout() DSL
│   └── NPLangs.js              # Multi-language declaration & block parser
├── npui-outliner-ext/          # Browser extension: Code Outliner & Comment Bookmarks
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── panel.html
│   ├── panel.js
│   └── icons/
└── npui-json-inspector/        # Browser extension: TreeView + GridView JSON Inspector
    ├── manifest.json
    ├── background.js
    ├── content.js
    ├── panel.html
    ├── panel.js
    └── icons/
```

---

## Core Libraries

### 1. `NPUI.js` (NoProblemUserInterface)
A self-contained UI toolkit using standard DOM APIs with no external CSS frameworks or build steps required.

#### Available Widgets
* **`NPUI.DockPanel`**: Root viewport container that manages global styles and singleton panel lookups (`NPUI.DockPanel.get(name)`).
* **`NPUI.HBox` / `NPUI.VBox`**: Horizontal and vertical layout containers.
* **`NPUI.TextBox`**: Single-line input with `.getValue()` and `.setValue()`.
* **`NPUI.IconButton`**: Toolbar button with icon and tooltip support.
* **`NPUI.Label`**: Inline status and metadata text label.
* **`NPUI.ListView`**: Scrollable vertical item list.
* **`NPUI.GridView`**: Sortable, filterable data table with multi-select, custom `sortKey` column definitions, and draggable column header resizers.
* **`NPUI.TreeView`**: Lazy-rendered hierarchical JSON/object tree with live multi-word search, `<mark>` match highlighting, automatic ancestor expansion, and JSONPath tracking.
* **`NPUI.PopupMenu`**: Contextual and dropdown menus supporting standard items, checkboxes, and radio groups.
* **`NPUI.SplitPane` & `NPUI.makeVerticalResizer`**: Split containers and draggable vertical split bars.

#### Declarative `Layout()` DSL
Build nested widget trees using concise layout strings (`|` for horizontal columns, `/` for vertical rows, `()` for nested groups, and `@NPUI.<Widget>` for widget types):

```javascript
var panel = new NPUI.DockPanel({ dockable: { name: "NPUI DevTools" } });

panel.Layout(
  "toolbar( searchBox@NPUI.TextBox, btnRefresh@NPUI.IconButton )@NPUI.HBox / " +
  "jsonTree@NPUI.TreeView / " +
  "mainGrid@NPUI.GridView",
  {
    searchBox: {
      placeholder: "Filter...",
      onkeyup: function() { panel.jsonTree.filter(panel.searchBox.getValue()); }
    },
    btnRefresh: {
      icon: "icons/refresh-24x24.png",
      title: "Rescan",
      onclick: function() { scanActiveTab(); }
    },
    jsonTree: {
      height: "240px",
      expandDepth: 2,
      onSelect: function(node) {
        if (node.isArray) panel.mainGrid.setData(node.value);
      }
    }
  }
);
```

---

### 2. `NPLangs.js`
A lightweight regex-based language helper that identifies code declarations and block boundaries without needing a full AST compiler.

* **Supported Languages:** JavaScript/JSX, TypeScript/TSX, Python, PHP, C/C++, C#, Java, Go, Rust, Ruby, Lua, Perl, Bash, PowerShell, SQL, VB/ASP, AutoIt, Haskell, and YAML.
* **Key Methods:**
  * `NPLangs.getDeclRegex(view)` — Resolves the declaration matcher by language ID or file extension.
  * `NPLangs.matchDeclaration(lineText, regex)` — Extracts `{ kind, name }` (e.g., `{ kind: "FUNCTION", name: "init" }`).
  * `NPLangs.getCommentStyle(view)` — Returns single-line/block comment delimiters for the active language.
  * `NPLangs.findBlockEnd(view, startLine)` — Finds the closing line of brace-delimited (`{ ... }`) or indentation-delimited blocks (including multi-line Python function signatures).

---

## Support
If my works helped you in any way, you can [support the project via Revolut](https://revolut.me/josipdrazin).

---
