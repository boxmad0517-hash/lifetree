# LifeTree

LifeTree is a local-first, interactive map of possibilities. Every tree has one root, with unlimited nested topic, goal, skill, milestone, activity, project and custom nodes (up to 2,000 nodes per imported tree).

- **Home / Tree / Outline:** browse, expand, pan, zoom, rearrange and edit the same hierarchy.
- **My trees:** create an empty tree or use suggested branches, open independent trees, rename, duplicate, archive and restore. Archived trees can be exported or removed explicitly.
- **Saving:** committed changes automatically save to the current browser profile. Node editor changes must be committed using Save changes. The save indicator reports errors and drafts; revision checks warn if another tab changed the same tree. If a conflict occurs, export your current map or save an independent copy. This is not a concurrent editing or account-sync system.
- **Backups:** export the entire current tree as JSON or all saved trees as a library backup. Import v1/v2 maps, share files or library backups as independent copies after a preview. Existing maps are never replaced by an import. Maximum input file size is 10 MB; actual storage capacity depends on the browser.
- **Sharing:** make a link or JSON snapshot. The recipient sees a preview and can save an editable copy. By default only the structure, types and relationships are shared; progress/interest/moods, notes, and history are optional. Titles and stage/type names are always included. Share links store the snapshot in the URL fragment, not on a server. They are not encrypted or revocable, and long links may be truncated by messaging apps; use a share JSON file in that case. Copy the plain website URL to invite a new visitor without sharing a map.

There is no build step or external dependency; publish via GitHub Pages (`main`, root). v1 and v2 single-tree storage migrates automatically into the local tree library; original storage entries are preserved. Personal maps are not uploaded or committed to the public repository. Clearing browser data may delete your saved trees; export backups regularly. There are no accounts or cloud sync.

- **Growth tree:** read-only geometric botanical visualization of the same hierarchy, with progress-colored nodes, topic-colored connections, a branch-color mode, focusable subtrees, node inspector, pan and zoom. Unrecorded progress remains neutral. Very large trees condense deep or dense nodes; focus a subtree to explore them.

- **Minimal Growth layout (v5):** straight recursive branches and circular dots with adjustable root and child angles, branch length, per-node rotation (drag a dot or use its slider), paper/night drawing surfaces, zoom, pan and label options. Layout preferences are saved with the current tree and included in exports. Dense branches automatically narrow their fan to reduce overlap.
- **Quick node actions:** right-click or use the ⋯ menu in Tree/Outline; Growth has direct quick edit, add child, details and delete controls. The deletion dialog can preserve children or remove an entire subtree, with undo until another map change or reload. Root cannot be deleted.
