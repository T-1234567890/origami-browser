# Origami Roadmap

Origami will continue focusing on native macOS browsing, useful built-in tools, contextual intelligence, and an open-source development model.

> This roadmap is directional, not a commitment. Features, scope, and target versions may change as Origami evolves.

Status key:

- ✅ = Implemented
- ~~Strikethrough~~ = Removed / deprioritized
- Normal text = Planned

When an entire version is complete, ✅ appears after its title instead of beside individual features. Crossed-out items remain crossed out.

## Release Overview

Origami's first Stable milestone is v1.1.1. Small fixes usually land in Beta updates. Small features may use patch versions, while larger feature groups use minor versions. This overview sets no calendar dates or individual Beta build commitments.

```mermaid
flowchart TD
    Validation["v1.1.1 — Stabilization and release validation"]
    Stable["First Stable release<br/>After release checks pass"]
    Tools["v1.2 — Translation and everyday tools<br/>Translation first"]
    PageAI["v1.3 — Page AI"]
    Extensions["v1.4 — Extensions"]
    Preview["Extension technical preview"]
    ExtensionStable["v1.4 Stable<br/>After compatibility and release checks"]

    Validation --> Stable --> Tools --> PageAI --> Extensions --> Preview --> ExtensionStable

    Validation --> BrowserChecks["Browser regression checks<br/>Downloads, PDF, exports and profiles"]
    Validation --> ReleaseChecks["Signed release and CI checks<br/>Passkeys, sandbox and distribution"]

    Tools --> Translation["Apple Translation<br/>Original, bilingual and translated views<br/>Recoverable originals"]
    Tools --> Simplifier["Page Simplifier"]
    Tools --> Tasks["Simple Task Widget<br/>Tasks, notes and current page as task"]
    Tools --> Network["Network tools<br/>Public IP, DNS and site diagnostics"]

    PageAI --> Questions["Ask This Page<br/>Select Text and Ask"]
    PageAI --> Conversation["Persistent conversation<br/>Context-aware panel"]
    PageAI -.-> ContextDB["Context Database<br/>Exploratory — no target version"]
    ContextDB --> Capture["Capture with sources<br/>Text, images, documents and video"]
    ContextDB --> Library["Local and offline library<br/>Downloads, drag-and-drop and manual add/edit"]
    ContextDB --> Markdown["First-class Markdown<br/>Import, edit, preview and export"]
    ContextDB --> Interfaces["Structured API and MCP"]

    Extensions --> Scope["Supported APIs and manifests"]
    Extensions --> Management["Permissions and management<br/>Compatibility validation"]

    classDef exploratory stroke-dasharray: 5 5;
    class ContextDB,Capture,Library,Markdown,Interfaces exploratory;
```

The main chain shows release order; feature branches summarize each milestone. The dotted Context Database branch is exploratory and has no assigned release. The detailed sections below define the scope.

## v1.0.x — Ship & Polish ✅

Focus on improving the existing browser rather than expanding scope.

- Stability, performance, and bug fixes
- Reader Mode improvements
- Peek / Split View polish
- RSS and JSON Reader fixes
- Media detection improvements
- Compact Mode refinement
- Release, update, and distribution pipeline polish

## v1.1 — Better Browsing ✅

- Peek 2.0 with structured, non-AI previews
- Content and ad blocking
- Migration from other browsers
- Connection security indicators
- Certificate information
- Profiles 2.0 / configurable profile sharing

Migration prioritizes bookmarks, history, tabs, and sessions. Website password importing is not implemented; Apple Passwords integration must not be assumed to provide a replacement until a supported path is verified.

Profiles should remain a single concept, with no separate Spaces system. They may provide isolated browsing contexts or lighter context switches, with configurable sharing or isolation for website data / sign-ins, history, bookmarks, appearance, and tab layout. Pinned tabs, tab groups, and open tabs can remain profile-specific. AI and search settings remain global.

## v1.1.1 — First Stable release

The v1.1 feature set is complete. See [GitHub Releases](https://github.com/T-1234567890/origami-browser/releases) for published builds and their changelogs.

### Release checklist

Most manual testing is complete. The checklist below records the scope of testing. Individual results, including passkey sign-in on the final signed build, have yet to be recorded here.

- Verify new-tab background and title-image replacement: repeated changes, cancellation, invalid/large files, profile switching and relaunch.
- Verify downloads on real sites, including Google Images Save Image As, duplicate filenames, cancellation/failure, simultaneous downloads, tab closure, private browsing and restored history. Confirm the normal-size download icon bounces when a download starts and file-type icons display correctly.
- Verify essential link/image context-menu actions and gallery Peek suppression. Copy Image currently uses the displayed snapshot for cross-origin images and is disabled in embedded frames.
- Verify printing and complete-page exports on complex sites, including CSS/assets and reopening saved pages offline. Document remaining fidelity limits.
- Verify the native PDFKit viewer on public, authenticated, large and encrypted PDFs: Save/Print, search, thumbnails, Back/Forward, duplicate tabs, Share/Preview and private-session cleanup. See [the PDF validation checklist](docs/native-pdf-viewer.md).
- Verify default-profile selection and bookmark-import merging across relaunch and shared/isolated profiles. Existing duplicate bookmark folders are not retroactively consolidated by the import fix.
- Verify the final signed release: approved passkey entitlement, sandbox permissions, update/distribution flow, and successful real-site passkey sign-in.
- Run relevant regression tests and Xcode Cloud tests. Keep CI checks independent of personal accounts and local Keychain contents.

## v1.2 — Everyday Tools

- ~~Local password manager~~
- Passkeys & Keychain Integration
  - ✅ Native website passkey sign-in through WebKit / Apple Passwords (confirmed on GitHub)
  - ✅ Keychain-backed storage for Origami-owned AI API keys
  - Validate passkey registration, multiple credentials, conditional mediation, cancellation and security keys across supported sites
  - Investigate deeper password-provider integration separately. Origami’s experimental password picker remains disabled.
  - Website password save/update — blocked by the native macOS API limitations in the inspected SDK; separate from manual filling
  - Verify native verification-code / TOTP AutoFill; preserve standard one-time-code fields without collecting codes or secrets
- Translate — Apple Translation, with original, bilingual, and translated views; preserve recoverable originals
- ~~Dictionary~~
- Page Simplifier
- Task Widget
- Network / Connection tools
  - Public IP information
  - DNS lookup
  - ✅ Certificate information
  - Site network information
  - Connection diagnostics
- ~~Quick Weather~~

The macOS menu lets users choose what to fill. Automatic website matching and password save/update remain separate areas of investigation. See [the authentication notes](docs/password-autofill.md) for SDK limitations and earlier experiments. Do not add a custom vault or private-API workaround.

Suggested implementation order: finish v1.1.1 release validation, then prioritize Translate, followed by the remaining Network / Connection tools, Page Simplifier, and the simple Task Widget. Keep password-provider investigation separate from these deliverable features; do not promise full Apple Passwords integration until the system picker and safe form filling work end-to-end.

The Task Widget should remain intentionally simple: a daily task list, free-form notes, and the ability to add the current webpage as a task. A small monthly calendar is lower priority. It is not intended to become a project-management system.

## v1.3 — Contextual Intelligence

- Ask This Page
- Select Text and Ask
- Persistent AI conversation while browsing
- Context-aware AI panel

Ask the Web remains the research-oriented mode, while these features should focus on the page or content the user is currently viewing.

For vertical-tab layouts, the AI conversation can appear alongside the webpage. For horizontal layouts, explore an appropriate side panel or floating/pinnable presentation.

### Context Database — Exploration

A Pinterest-like visual multimedia library, placed alongside Page AI as a related exploration. It has no target version or delivery commitment.

- Capture text, images, documents, and video while preserving sources
- External file drag-and-drop and manual add/edit
- One-click local download and offline access for supported content
- First-class Markdown import, editing, preview, and export
- Structured API and MCP server as desired interfaces if pursued

Avoid full automatic browsing-history capture or deep indexing.

## v1.4 — Extensions

- Extension compatibility
- Permission handling
- Extension management
- Define a realistic supported API / manifest scope before claiming broad compatibility
- Evaluate Apple Passwords / third-party credential extension compatibility only through documented, supported integration; an extension host alone does not establish compatibility

Treat extensions as a major engineering area rather than a small feature.

Start with a technical preview of the defined extension scope; move to Stable after validating permissions, management, compatibility, and release checks.

## Principles

- Native to macOS
- WebKit-first
- AI-native, never AI-required
- Useful without an account
- Privacy-conscious and local-first where practical
- Open source
- Avoid adding complexity when a simpler browser-native solution works better
