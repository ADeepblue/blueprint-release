# Blueprint

A text-first flowchart and sequence-diagram tool. The diagram is plain text, so people and AI agents can both read and edit it; the desktop app and the DSH Blueprint tab use the same files.

## Open and edit

- `.flow` = flowchart; `.tflow` / `.seq` = sequence diagram.
- Open a file with **File → Open…**, drag it into the window, or create a new diagram.
- Autosave is on by default (about 0.5 s after a change). In Settings you can switch to **Ctrl+S only**, change the language, change the **review font size**, or choose a **background image**. Fill mode (cover crop / contain / stretch), opacity, and **Crop…** appear only after an image is selected. Crop lets you drag over the image and into a 50% margin around it to choose the part to keep; only the overlap with the image is cropped; the result is saved as a new image in app data. The chosen image is copied into app data, so moving or deleting the original does not break it. If the stored image is missing or unreadable, the background setting is cleared and an error is shown. The setting is global and is not written into diagram files.
- The same file opens in the desktop app and in the DSH Blueprint tab. The desktop app can edit both diagram types; the DSH tab now supports basic sequence editing (participants, messages, notes, dashed messages, add/delete, save, undo) alongside flowchart editing and reviews.
- Closing a tab with unsaved changes asks first. Closing the whole window with unsaved changes (including reviews) also shows an “Unsaved changes” warning before leaving.

## Flowcharts

- Add boxes and arrows, with `step`, `decide`, `state`, and `io` node kinds.
- **Decision nodes must be explicit**: select a node and tick **Decision node** in its properties (this writes `decide`). A `decide` node renders as a diamond when it has two or more outgoing edges; with one outgoing edge it keeps a rounded shape. The type is not guessed from question marks or edge labels.
- Flowcharts default to a **vertical** layout. Use the toolbar direction button to switch to horizontal. Long diagrams fit by width and scroll vertically.
- Groups, side notes, arrow notes, and review annotations are supported.
- Right-click a node for actions including **Add review**. Reviews on nodes and arrows can be edited in the right panel, assigned a role, toggled read/unread, and deleted.
- `@roles` is optional and per-file. If it is missing, create or enter one role first; later reviews inherit it.
- **Archive read reviews…** (File menu or the Manage roles dialog) appends read reviews to a sibling `<source>.flowlog.md` and then removes them from the active diagram. Unread reviews stay. Archiving never runs automatically on open; the AI should read the active diagram, not the archive, unless you ask for history.

## Sequence diagrams

- Add participants and messages, including dashed return/async messages.
- Fragments: `par`, `alt`, `opt`, `loop`, nestable. A fragment's horizontal frame shrinks to the participants used by its messages.
- Select a block to move it up/down with the arrow keys or the block panel buttons. Selecting a nested block adds a new message after it inside its parent branch.
- Messages in the same branch can be dragged to reorder. Drag into a fragment branch to move a message there; the outer frame chain is preserved.
- The block panel lists each branch with ↑ / ↓ / **＋Insert after** controls; branch numbers follow the visible order.
- Reviews, roles, read/unread, and archive work the same way as in flowcharts.

## Formats

Flowchart quick reference:

```text
@title Title
A -> B
B ->|condition| C
decide Is it valid?
state Pending
io Input
note "side note" -> B
note "arrow note" => A -> B
@roles Review, Product
review "needs confirmation" [Review] -> B
review "resolved" [Review] {read} => A -> B
```

Sequence quick reference:

```text
@kind sequence
@title Title
@roles Review
participant User
participant API
User -> API: request
API --> User: response
par Parallel
  User -> ServiceA: request
and
  User -> ServiceB: request
end
alt Success
  API -> User: result
else Failure
  API --> User: error
end
```

Review lines may use a role in `[brackets]` and `{read}` for handled items. Reviews are review comments, not execution semantics; do not reopen handled reviews unless the user asks.

## Export image

- **File → Export Image…** exports the current diagram as **PNG** or **SVG**.
- Only the diagram is exported (no toolbar), cropped to the actual content bounds with 30px of padding.
- Export uses the full diagram bounds, independent of the current window size and zoom. Very large PNGs may need more memory.
- Selection highlights are removed from the export. If a background image/opacity is active, it is included as currently displayed; clear it in Settings first if you want a clean background.

## Shortcuts

| Key | Action |
|---|---|
| `Ctrl+N` / `Ctrl+T` | New flowchart / new sequence |
| `Ctrl+O` | Open |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+,` | Settings |
| `Ctrl+A` | Select all messages or nodes when focus is not in an input |
| `↑/↓` or `Alt+↑/↓` | Move selected messages/blocks/nodes |
| `N` | New successor / adjacent message |
| `L` | Link from selection |
| `P` | Wrap selected messages as `par` |
| `Delete` | Delete selection |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+0` | Fit canvas |

## DSH plugin

The DSH Blueprint tab shares the same parser, layout, and file format. It shows flow review badges and panels, supports lightweight review editing (add, edit, role from existing roles, read/unread, delete), and shares the flowchart direction toggle. It also supports basic sequence editing: select participants or messages to edit labels, endpoints, dashed style, and notes; add or delete participants/messages; save and undo. Full fragment editing and role management remain in the desktop app.

## Release layout

- `app/Blueprint.exe` — portable desktop app
- `app/resources/app.asar` — packaged application
- `Blueprint-<version>-win64.zip` — distributable archive
