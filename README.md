<div align="center">

# Craft Docs Pro: Block-Based Document Editor & Workspace for Windows 10 & 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://liftoff0901.github.io/craft-docs-pro/)

[![powershell](https://img.shields.io/badge/POWERSHELL-CORE-dc2626?style=social&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-GREEN-2ea44f?style=social&labelColor=0d1117)]() [![system](https://img.shields.io/badge/SYSTEM-WINDOWS_10_%7C_11-ef4444?style=social&labelColor=0d1117)]()

</div>

---

Craft Docs Pro is a block-based document editor for Windows 10/11 that organizes content as typed, reorderable blocks within a structured page tree. It supports nested pages, inline media cards, shared workspaces, and version history, giving teams a dependable foundation for documentation and research writing. Every block retains its type and metadata through restructuring and export, preserving heading levels, table grids, and nested lists in PDF, DOCX, and Markdown output. The desktop build pairs a keyboard-driven editing canvas with a command-line helper for headless export and workspace indexing, making it practical for both interactive authoring and scripted documentation workflows.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Block-Based Canvas** — Compose documents as reorderable, typed blocks with drag handles, slash-command insertion, and per-block metadata that survives restructuring.

- **Nested Page Hierarchy** — Organize content into arbitrarily deep page trees, with drag-and-drop reparenting and breadcrumb navigation across the workspace.

- **Inline Media Cards** — Embed images, tables, code snippets, and file attachments directly into the flow as typed cards that retain their rendering on export.

- **Shared Workspaces** — Provision team workspaces with role-scoped permissions, per-page access control, and synchronized editing across Windows 10/11 clients.

- **Version History** — Snapshot every document save, compare revisions side by side, and restore any prior state without leaving the editor.

- **Structured Export Pipeline** — Render documents to PDF, DOCX, and Markdown while preserving heading levels, table grids, media card placement, and nested list depth.

- **Backlink Graph** — Cross-reference blocks between pages and inspect inbound and outbound references from a dedicated sidebar panel.

- **Focus Mode** — Dim inactive blocks and collapse the sidebar for distraction-reduced, single-document writing sessions.

- **Tray Sync Agent** — Maintain background workspace synchronization with pause, resume, and conflict listing available from the system tray.

- **Headless CLI Helper** — Drive export, indexing, and template application through `craft-cli.exe` for scheduled jobs and scripted pipelines.

- **Keyboard-Driven Outlining** — Move, duplicate, and restyle blocks entirely from the keyboard, with a command palette and quick switcher for document navigation.

- **Document Templates** — Ship with meeting minutes, project brief, decision log, and weekly review structures that apply as starting scaffolds rather than locked formats.

## How it works

Craft Docs Pro operates on a document model where every piece of content is a discrete, typed block—headings, paragraphs, checklists, code fragments, tables, callouts, and media embeds—stored in a local SQLite database and rendered through a virtualized canvas. Each block carries its own type identifier, metadata, and ordering index, which lets the editor reorder, duplicate, or restyle content without touching neighboring blocks or flattening nested structures. Nested pages are represented as child nodes in a workspace tree, so hierarchy is preserved across moves, exports, and synchronizations.

Inline media cards are resolved lazily: a card holds a reference to an asset in the workspace cache, and the renderer pulls thumbnails or previews on demand rather than embedding binary payloads in the document record. This keeps workspace databases compact and lets attachments be deduplicated when the same asset appears across multiple documents.

Shared workspaces use a revision-based synchronization model. Every block mutation produces an incremental revision entry, and the tray sync agent reconciles revisions between devices by comparing block-level vectors rather than whole-document diffs. When two devices modify the same block while offline, the conflict resolver flags both revisions for manual review in the sidebar, leaving all other blocks merged automatically. Version history is derived from the same revision log, so any prior document state can be reconstructed by replaying revisions up to a chosen timestamp.

Exports run through a separate rendering pipeline that maps block types to target format primitives—heading levels to DOCX styles, tables to grid structures, checklists to native task lists—so structure survives the round trip into PDF, DOCX, or Markdown. The headless helper exposes the same pipeline for scheduled or scripted conversions, and the search index is rebuilt from block records whenever the workspace schema changes.

## Compatibility

Craft Docs Pro targets Windows 10 (21H2, x64) and Windows 11 (23H2, x64) on desktop hardware, with the installer deploying the block editor, the `craft-cli.exe` headless helper, the tray sync agent, and the bundled document templates as a single package. Minimum configurations run a dual-core 1.8 GHz CPU with 4 GB RAM and 600 MB of system-drive space, while recommended configurations pair a quad-core 2.5 GHz or better CPU with 8 GB RAM (16 GB for large workspaces) and a 2 GB SSD allocation for the workspace cache. Displays at 1366 x 768 with 100% scaling are supported, and x 1080 at 125% scaling is recommended for multi-panel layouts.

Workspace storage is local-first: the application writes its database to `%LOCALAPPDATA%\CraftDocsPro\Workspaces\` and operates fully without network access when the tray sync agent is disabled. Enabling sync connects the workspace to a Microsoft Store or direct installer build with cloud sync provisioned, and conflict resolution, backlink indexing, and version history operate identically in both modes. Export compatibility covers PDF with embedded font subsets, DOCX targeting the Word feature level (with a `word2010` fallback for older Office installations), Markdown for repositories and static site generators, single-file HTML for offline distribution, and native hosted pages rendered from the block model.

Shell integration registers "Open in Craft" in the Explorer context menu for `.craft`, `.md`, and `.docx` files, and the command-line helper accepts the same workspace and template arguments as the desktop application for scheduled export jobs. Configuration is read from `%APPDATA%\CraftDocsPro\config.json`, machine-wide templates from `%PROGRAMDATA%\CraftDocsPro\Templates\`, and per-user shortcut overrides from `%APPDATA%\CraftDocsPro\keybinds.json`. Keyboard-driven workflows rely on the command palette, slash-menu block insertion, and the quick switcher, all of which are available regardless of workspace size or sync state. Builds are distributed through the stable, beta, and pinned update channels, and each channel preserves the same block schema so documents authored on one channel open without conversion on another.

## FAQ

### Does Craft Docs Pro require a network connection to function?[](#does-craft-docs-pro-require-a-network-connection-to-function)

No. The editor, block canvas, local workspace database, and file exports run entirely on the local machine. Network access is only consumed by optional capabilities such as hosted page sharing and the tray sync agent; both can remain disabled for air-gapped or local-only workflows.

### How does version history interact with the local workspace database?[](#how-does-version-history-interact-with-the-local-workspace-database)

Each save writes a block-level revision entry into the per-document store under the local workspace path. History is retained per document according to the configured retention window, and restoring a revision rewrites the affected blocks while preserving the current document identity. Revisions remain queryable through the sidebar history panel without contacting any external service.

### Can I run multiple workspaces simultaneously?[](#can-i-run-multiple-workspaces-simultaneously)

Yes. The tray agent manages one active workspace per window, and additional workspaces open in separate processes. Use the `-workspace` flag with the CLI helper to target a specific workspace during headless operations, and confirm the active workspace name in the title bar before exporting.

### What is the difference between a hosted page and a file export?[](#what-is-the-difference-between-a-hosted-page-and-a-file-export)

A hosted page renders native blocks with live permission scope and expiry, and reflects later edits to the source document. A file export captures a point-in-time snapshot in PDF, DOCX, Markdown, or single-file HTML. Use hosted pages for stakeholder review and file exports for archival handoffs or offline distribution.

### How are inline media cards stored and exported?[](#how-are-inline-media-cards-stored-and-exported)

Media cards reference local assets and store their metadata as block properties. During PDF and DOCX export, assets are embedded into the output file; Markdown export writes relative asset references alongside the document. Single-file HTML export inlines assets so the output remains portable as one artifact.

### Is the desktop application accessible without a paid subscription?[](#is-the-desktop-application-accessible-without-a-paid-subscription)

The core editor, block canvas, local workspaces, structured export, and version history operate under the bundled license terms described in the License section. Hosted page sharing and cloud sync are optional capabilities governed by their own entitlement scope; consult the License section for the authoritative breakdown of what each tier enables.

### How do I keep a workspace consistent across team members without cloud sync?[](#how-do-i-keep-a-workspace-consistent-across-team-members-without-cloud-sync)

Export the workspace to a shared repository format using the CLI helper, then reconcile changes through your existing version control workflow. Because blocks carry stable identifiers, diffs remain readable at the block level and merge conflicts are localized rather than spreading across an entire document.

### What happens when a Windows update interrupts an active export?[](#what-happens-when-a-windows-update-interrupts-an-active-export)

Partially written export files are marked as incomplete in the export scratch directory and are not presented as finished artifacts. Relaunch the application, clear any stale lock in the cache directory, and re-run the export. The source document is unaffected because exports write to a separate staging path before relocation.

## Disclaimer

Craft Docs Pro is provided as-is, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Craft Docs Pro is an independent, third-party application distributed separately from Microsoft Corporation. Windows, Word, and Microsoft Store are trademarks of Microsoft Corporation. Document format support, export fidelity, and rendering behavior follow the vendor's published release notes for the installed build; verify version-specific behavior against that build before relying on it for production handoffs.

The desktop app, `craft-cli.exe` helper, and system-tray sync agent operate on local workspace data under `%LOCALAPPDATA%\CraftDocsPro\` and on shared workspaces configured for the active profile. Backups of workspace databases and exported documents remain the responsibility of the operator. Sync conflict resolution, hosted page sharing, and export output should be validated in a staging workspace prior to team-wide rollout.

## License

Craft Docs Pro is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software for both personal and commercial purposes.

Under the terms of this license, you may:

- **Use** the software for any purpose, including internal team documentation, client deliverables, and research writing workflows.
- **Modify** the source code to adapt block types, export pipelines, or workspace behavior to your organization's requirements.
- **Distribute** original or modified copies, provided the copyright notice and permission notice are retained in all copies or substantial portions of the software.
- **Sublicense** the software as part of a larger internal or commercial product, subject to the same notice-retention requirement.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

Redistribution obligations are limited to preserving the license text and attribution notices. No copyleft requirement applies to downstream works, and no royalty or fee is imposed on derivative distributions. For teams integrating the CLI helper or tray sync agent into automated pipelines, the license permits headless invocation and scripted export without additional authorization.

The full license text accompanies the installed build and is available in the source distribution. Consult it for the binding terms governing your specific use case.