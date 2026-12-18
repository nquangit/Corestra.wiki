**English** · [Tiếng Việt](VI-Workspace)

# Working with the Corestra UI

Shared building blocks you meet on every tab.

## Command palette

**Ctrl+Alt+K** (customizable on Project > Hotkeys) opens a search box at the top centre of the Corestra tab. Type a few letters to:

- go to a tab, flow, Auth/Session profile or settings page;
- run something quickly: Run flow, Run Auth Now, Validate Access project, Toggle details, Open Log.

Enter / → opens, Esc closes. The key works only while the Corestra tab is shown.

## Drawers

Auth Providers, Auth Profiles, Flowise **⚙ Flow settings** and the Access Testing editors open as a panel over the right side of the tab instead of a dialog:

- Closing the drawer (Close or Esc) **saves**; **Ctrl+S** saves without closing.
- A record that cannot be saved yet (for example the Flow Contract still has errors) asks **Discard and close** or **Keep editing**.
- The left menu lists the sections; a badge next to a section shows its error or rule count.
- Switching to another Corestra tab hides the drawer; coming back shows it again.

## Left column and detail tabs (Flowise, Manual Testing)

- The left column (about 450 px) holds the steps on top and the detail tabs below: Flowise **Rules · Target · If/Then · Trigger**, Manual Testing **Variables · Compare · Rules · If/Then · Watch**. Request | response use the full height on the right.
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
