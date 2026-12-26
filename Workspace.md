**English** · [Tiếng Việt](VI-Workspace)

# Working with the Corestra UI

Shared building blocks you meet on every tab.

## Command palette

**Ctrl+Alt+K** (customizable on Project > Hotkeys), or the search button at the top of the icon rail, opens a search box at the top centre of the Corestra tab. Type a few letters to:

- go to a tab, flow, Auth/Session profile or settings page;
- run something quickly: Run flow, Run Auth Now, Validate Access project, Toggle details, Open Watch / Open Global Retry / Open Log, **Test a template as other actors…**;
- open **Getting started**, or a **Help: …** command, which opens the matching page of this wiki in your browser (when no browser can be opened, the link is copied).

Enter / → opens, Esc closes. The key works only while the Corestra tab is shown.

## Getting started

The checklist icon on the rail (or the palette command **Getting started**) opens three short recipes: capture a multi-step flow; live re-login for an actor; an access-control matrix. Each step ticks itself (**Done**) once the project shows it done, and **Go** jumps to where it is done. The view opens by itself the first time Corestra is shown on an empty project.

## Icon rail

A strip of icons (36 px) in Burp's panel colour, a shade darker, at Corestra's far right edge, on every tab. From top to bottom, with a line (or a title, while names are shown) between groups:

- The **search** button opens the command palette.
- **Live traffic**: **Sessions** (`Ctrl+Alt+U`, see [Session Handler](Session-Handler#quick-actions-the-sessions-view)), **Shadow** (see [Shadow Replay](Shadow-Replay)), **Global Retry** (`Ctrl+Alt+G`), **Watch** (`Ctrl+Alt+W`). **Diagnostics**: **Log** (`Ctrl+Alt+N`). **Help**: **Getting started**. These are always there and keep their place on every tab. The keys are customizable on Project > Hotkeys.
- The group named after the **current tab**: Flowise has **Target**, **If/Then** and **Trigger** of the selected step; Manual Testing has **Compare** and **If/Then**. Drawers set aside follow under **Waiting**.
- **View names** (last button of the rail) chooses when the names are shown next to the icons, for all projects:
  - **Show names on hover** (default): rest the mouse on the rail and the names open to the left, over the content, which does not move; they close once the mouse has left the whole open area. Clicking a bare icon opens its view and keeps the names in until the mouse leaves the rail.
  - **Always show names**: the rail stays open and the content gets narrower.
  - **Icons only**: the names never open; an icon's tooltip says what it is.
- Click an icon to open its view, click it again to hide it (its state is kept). Every icon is orange on a grey tile; the view on screen has a Burp-orange tile with a white icon, a hidden one an orange outline.
- A neutral number pill at the top-right counts what the view holds for the selected step (for example the enabled If/Then rules; `9+` above 9). A dot at the bottom-right means news (the Log tooltip counts new errors and warnings); a disc with **!** is a state that lasts until you change it (for example live session handling is paused).
- A view opens as a drawer from the right edge: drag its left edge (the grip; only it shows the resize cursor) to resize, **pin** it to dock it (the tab's content shrinks instead of being covered). Width and pin are remembered per view.
- Esc or a click outside an unpinned view: with **nothing unsaved** the view **closes** (no outline on its icon); with unsaved edits (for example the If/Then rule page, an unsaved Auth Provider) it is **stashed** and its icon gets an orange outline.
- Each **kind** of drawer keeps one stash at a time: one Flow settings, one Auth Provider, one Auth Profile, one If/Then… can wait together, each with its own rail item. Opening the same kind for another record while the old one has unsaved edits asks **Back to …** or **Close it and open …**.
- Watch, Global Retry, Log, Sessions, Shadow and Getting started stay open when you switch tabs.

## Drawers

Auth Providers, Auth Profiles, Flowise **⚙ Flow settings** and the Access Testing editors open as a panel over the right side of the tab instead of a dialog (it appears at full width at once, without a slide):

- Closing the drawer (Close or Esc) **saves**; **Ctrl+S** saves without closing.
- Auth Provider and Auth Profile drawers also save when they are **hidden** (a click outside, Esc, another drawer, another Corestra tab), so a run started elsewhere sees what the drawer shows. A record that is not valid stays stashed with the reason on a **Not saved** pill.
- Views with an explicit **Save** (Global Retry, Shadow settings, the Flow settings rule editor) show a **Not saved** pill while they hold edits; Esc or a click outside then only hides them (stashed, edits kept) and **Ctrl+S** saves.
- A record that cannot be saved yet (for example the Flow Contract still has errors) asks **Discard and close** or **Keep editing**.
- Forms that are not records (finding draft, **Generate Matrix**, **Run race**, template import) are also set aside with what you typed when you click outside; opening another one asks first (v0.56.0).
- The left menu lists the sections; a badge next to a section shows its error or rule count.
- Switching to another Corestra tab hides the drawer; coming back shows it again. A drawer page that was hidden while you switched Burp's theme is redrawn in the new theme when it opens.
- One drawer is on screen at a time. A stashed drawer (for example **⚙ Flow settings** with unsaved edits) leaves a temporary icon on the icon rail, below the views (group **Waiting**); click it, press `Ctrl+Alt+B` (a waiting drawer comes back first), or open the same record again (for example click **⚙ Flow settings** again) to bring that drawer back. A record never has two drawers.

## Undo, questions and filters

- Removed rules, steps, rows and conditions go at once and come back with **Undo** (in the message at the bottom right, or Ctrl+Z in the list) until the next change.
- Corestra asks first only when something cannot be brought back (results, evidence, stored session values, log entries) or is still used elsewhere. The buttons say what they do, e.g. **Delete 3 rows** · **Keep**.
- **⋯** on the hovered or selected row opens the row's menu (also Shift+F10). Lists with 15 or more items have a filter; it says how many items it hides.
- A red bar **Not saved: …** above the tabs means Corestra could not write to the project file yet; the changes still work but would be lost when Burp closes. Click **Retry**.

## Left column and detail tabs (Flowise, Manual Testing)

- The left column (420 px, at least 340) holds the steps on top and the detail tabs below: Flowise **Rules**, Manual Testing **Variables · Rules** (Target, If/Then, Trigger and Compare are on the icon rail). Request | response use the full height on the right.
- **⤢** maximizes the tabs (the step list becomes a `Step n/N · name ▾ ◀ ▶` selector), **▾** collapses them (Ctrl+Alt+D); double-clicking a tab title also maximizes. Mode and divider are kept per flow.
- **«** hides the whole column to a thin strip.
- **⧉** pops the detail tabs and the step's rail views (Flowise: If/Then, Trigger, Target; Manual Testing: If/Then) out to their own window (one per workspace), for example on a second screen. The window follows the selected step; the column keeps the steps over a **Bring back · Focus** bar. Closing the window (X, Esc) or **Bring back** docks the tabs again as they were. The window position is remembered; if its screen is gone it opens centred on Burp's screen.
- Flowise: **Editor | ◉ Highlight** (Ctrl+Alt+I) shows where extract rules read and inject rules write; see [Highlight view](Flowise-Flows-and-Steps#highlight-view).
- The Flowise request template is view-only: new steps come from capture, **+ Add step → Paste raw request…** or **From Proxy history…**.

## Empty tables, menus, notifications

- An empty table shows what to do next with buttons (for example **+ Add extract rule**, **Auto extract**); right-click still opens the full menu.
- Right-click menus are grouped by colour: create (blue), edit, clipboard (purple), run (green), suggest (amber), delete (red).
- Short notifications (Saved, Copied…) appear at the bottom right and fade out.
- Dialogs keep the size you drag them to and reopen at that size.

## Watch console

See [Watch](Watch#check-on-demand-console).
