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

A 36 px strip of icons in Burp's panel colour, a shade darker, at Corestra's far right edge, on every tab:

- **Top group**: views of the current tab (Flowise: **Target**, **If/Then** and **Trigger** of the selected step; Manual Testing: **If/Then** and **Compare**).
- **Bottom group** (always there): **Watch** (`Ctrl+Alt+W`), **Global Retry** (`Ctrl+Alt+G`), **Log** (`Ctrl+Alt+N`), **Sessions** (key icon, `Ctrl+Alt+U`, see [Session Handler](Session-Handler#quick-actions-the-sessions-view)), **Shadow** (two-person icon, see [Shadow Replay](Shadow-Replay)) and **Getting started** (checklist icon). They are not tabs. The keys are customizable on Project > Hotkeys. The search button at the top opens the command palette.
- Click an icon to open its view, click it again to hide it (its state is kept). Every icon sits on a grey tile; the view on screen has a Burp-orange tile with a white icon, a hidden one an orange outline.
- A neutral number pill at the top-right counts what the view holds for the selected step (for example the enabled If/Then rules; `9+` above 9). A dot at the bottom-right means news (the Log tooltip counts new errors and warnings).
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
- The left menu lists the sections; a badge next to a section shows its error or rule count.
- Switching to another Corestra tab hides the drawer; coming back shows it again. A drawer page that was hidden while you switched Burp's theme is redrawn in the new theme when it opens.
- One drawer is on screen at a time. A stashed drawer (for example **⚙ Flow settings** with unsaved edits) leaves a temporary icon in the middle of the icon rail; click it, press `Ctrl+Alt+B`, or open the same record again (for example click **⚙ Flow settings** again) to bring that drawer back. A record never has two drawers.

## Left column and detail tabs (Flowise, Manual Testing)

- The left column (about 450 px) holds the steps on top and the detail tabs below: Flowise **Rules**, Manual Testing **Variables · Rules** (Target, If/Then, Trigger and Compare are on the icon rail). Request | response use the full height on the right.
- **⤢** maximizes the tabs (the step list becomes a `Step n/N · name ▾ ◀ ▶` selector), **▾** collapses them (Ctrl+Alt+D); double-clicking a tab title also maximizes. Mode and divider are kept per flow.
- **«** hides the whole column to a thin strip.
- **⧉** pops the detail tabs out to their own window (one per workspace), for example on a second screen. The window follows the selected step; the column keeps the steps over a **Bring back · Focus** bar. Closing the window (X, Esc) or **Bring back** docks the tabs again as they were. The window position is remembered; if its screen is gone it opens centred on Burp's screen.
- Flowise: **Editor | ◉ Highlight** (Ctrl+Alt+I) shows where extract rules read and inject rules write; see [Highlight view](Flowise-Flows-and-Steps#highlight-view).
- The Flowise request template is view-only: new steps come from capture, **+ Add step → Paste raw request…** or **From Proxy history…**.

## Empty tables, menus, notifications

- An empty table shows what to do next with buttons (for example **+ Add extract rule**, **Auto extract**); right-click still opens the full menu.
- Right-click menus are grouped by colour: create (blue), edit, clipboard (purple), run (green), suggest (amber), delete (red).
- Short notifications (Saved, Copied…) appear at the bottom right and fade out.
- Dialogs keep the size you drag them to and reopen at that size.

## Watch console

See [Watch](Watch#check-on-demand-console).
