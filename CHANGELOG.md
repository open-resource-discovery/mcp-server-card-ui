# CHANGELOG

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) rules.

## [unreleased]

## [[0.2.5](https://github.com/open-resource-discovery/mcp-server-card-ui/releases/tag/v0.2.5)] - 2026-12-03

### Changed

- Updated UI, routing, build, linting, and testing dependencies, including
  `@open-resource-discovery/ui-components` to `0.3.2`, Vite to `8.4.0`,
  and Vitest to `5.1.2`.
- Consolidated Renovate updates for DOMPurify, selector parsing, Joi, URI
  handling, HTTP body parsing, redirects, and WebSockets. Retained TypeScript
  `5.9.3` and Node 22 types for compatibility with the current linting tools
  and the library's minimum supported Node version.
- Require npm `11.20.0` or later for repository development and Node `26`
  for the website. The published library supports Node `22.23.5` or later,
  with CI unit tests covering Node `22`, `24`, and `26` and a packed-library
  consumer check on the minimum supported version.
- Run website asset preparation explicitly during start and build commands
  so these steps work with lifecycle scripts disabled.

### Security

- Hardened dependency installation and CI trust in
  [#222](https://github.com/open-resource-discovery/mcp-server-card-ui/pull/222):
  disable install lifecycle scripts by default, enforce strict peer resolution,
  require a two-day minimum package release age, and use committed lockfiles
  in CI and Docker builds.
- Pinned GitHub Actions and Docker images to immutable revisions, added
  ownership for CI and dependency configuration, and restricted workflow
  permissions and release jobs to their required scope.
- Limit authenticated PR previews to branches in this repository while
  retaining ordinary validation for external pull requests.
- Refreshed dependency resolutions and security overrides, including a
  Docusaurus-specific Tinypool fix, and removed obsolete overrides.
- Applied `npm audit fix` to both dependency trees, updating `cross-spawn`
  and Terser, and pinned a patched WebSocket driver for SockJS to resolve
  the remaining website audit findings.

## [[0.2.4](https://github.com/open-resource-discovery/mcp-server-card-ui/releases/tag/v0.2.4)] - 2026-10-27

### Fixed

- Removed "shadow" of the search icon
- Confined the bundled `ui-components` `.ord-ui` reset to `.ord-ui:where(.mcp-root)` in the library build so it no longer zeroes padding/margins on a host app's own `.ord-ui` elements.

## [[0.2.3](https://github.com/open-resource-discovery/mcp-server-card-ui/releases/tag/v0.2.3)] - 2026-09-25

### Changed

- Upgraded `@open-resource-discovery/ui-components` to `^0.2.0`.
- Removed local highlight.js CSS token overrides (`--hljs-*` variables and
  `.mcp-root .hljs-*` rules) — syntax highlighting is now bundled and managed
  inside `ui-components`.
- Removed local scoped preflight CSS reset (`.mcp-root :where(*)` block and all
  element resets) from `styles.css` — the reset is now provided by
  `ui-components`' own `.ord-ui`-scoped reset, which covers `.mcp-root` since
  `ThemeRoot` renders both classes on the same element.

### Fixed

- Fix inline `<code>` chip background in the standalone bundle by mapping
  `--color-code` and `--color-code-foreground` to `ui-components`' `--ord-code-bg`
  and `--ord-code-fg` tokens — without this, `bg-code`/`text-code-foreground`
  utilities were not generated and bare `<code>` elements fell through to the host
  page's code background (e.g. Docusaurus/Infima's `--ifm-code-background`).
- Prevent malformed ORD configuration, document, MCP resource, and persisted
  server data from crashing the playground. Invalid entries are skipped with
  detailed inline errors, and malformed optional fields on an otherwise valid
  server are sanitized (dropped) rather than discarding the whole server — so
  valid resources from partial discoveries, including persisted custom servers,
  remain usable.
- Resolve ORD document and MCP entry-point references using redirect-aware ORD
  base and document-relative URL rules, and avoid treating a failed ORD endpoint
  as a direct MCP server.
- Reject discovered MCP entry points whose resolved URL uses an unsupported
  scheme — only `http:`, `https:`, and the playground's internal `mock:` scheme
  are accepted — so a malformed ORD document cannot inject a non-connectable
  server URL.
- Continue adding the remaining servers when an ORD discovery batch contains
  duplicate or already-known IDs instead of aborting on the first collision. The
  batch completes cleanly as a no-op when every discovered server already exists,
  and otherwise auto-connects to the first newly added server.
- Keep connection URL input separate from the active session so discovery and
  server switching cannot send session credentials or teardown requests to the
  newly entered URL.

## [[0.2.1](https://github.com/open-resource-discovery/mcp-server-card-ui/releases/tag/v0.2.1)] - 2026-06-25

### Changed

- Replace `vite-plugin-dts` with `tsc` + `tsc-alias` for declaration emission. The plugin emitted only top-level entry `.d.ts` files, which broke consumer type resolution for re-exported subpaths. The new pipeline emits the full declaration tree (97 `.d.ts` files) and rewrites `@lib/*` / `@/*` path aliases to relative imports so types resolve in installed consumers.
- Strip side-effect CSS imports (`import "./styles.css"`) from emitted `.d.ts` via `scripts/strip-css-from-dts.mjs` — the CSS file is renamed to `index.css` at vite build time, so the original path no longer exists and tripped strict (`skipLibCheck: false`) consumers.
- Extend `package.json#files` whitelist with `dist/{components,hooks,mock,stores,types,utils}/**/*.d.ts` so the supporting declaration files actually ship in the npm tarball.
- Migrate all UI components (`Button`, `Badge`, `Card`, `Collapsible`, `Input`, `Select`, `Tabs`, `Switch`, `Separator`, `CodeBlock`, `MarkdownText`, `PasswordInput`) to re-export from `@open-resource-discovery/ui-components`, removing local shadcn-based implementations.
- Replace `InfoCard`-based server overview layout with components from `@open-resource-discovery/ui-components`: `InfoCard`, `SectionCard`, `CollapsibleSection`.
- Refactor `ToolCard`, `PromptCard`, `ResourceCard`, and all overview sections (`CapabilitiesSection`, `RemotesSection`, `ToolsSection`, `PromptsSection`, `ResourcesSection`, `AuthenticationSection`, `ExtensionsSection`, `ClientRequirementsSection`) to use library components.
- Align CSS layer setup (`@layer theme, base, components`) and Tailwind import style with `@open-resource-discovery/ui-components` conventions.
- Strip `@layer` wrappers from the standalone IIFE bundle so Tailwind utilities take precedence over unlayered host-page styles (e.g. Docusaurus Infima).
- Switch `MCPConnectionSettings` transport/auth selects from shadcn `Select` to `Select.Root` compound API from the library.
- Fix `Select.Value` in `FunctionInput` to display tool/prompt `title` instead of raw `name` when the two differ.

### Fixed

- Standalone bundle: mark `@base-ui/utils/store/createSelectorMemoized.js` as a module with side effects during the standalone IIFE build. Reselect's `package.json` declares `sideEffects: false`, which led rolldown (vite 8) to consider the top-level `createSelectorCreator({ memoize: lruMemoize, ... })` call inside that module as pure. It dropped the `reselect` import bindings but kept the call expression — producing `ReferenceError: createSelectorCreator is not defined` at runtime when the bundle loaded inside Docusaurus. A `resolveId` hook now returns `moduleSideEffects: true` for that module, so rolldown keeps the reselect bindings alongside the call site.
- Publish full declaration tree so consumers can resolve types from the npm tarball — previously only the 5 entry-point `.d.ts` files shipped and any subpath import (or even the main entry's re-exports from `./components/...`, `./stores/...`, etc.) failed with `TS2307: Cannot find module`.

- E2E tests: update `data-state="active"` assertions to `data-active=""` to match Base UI's tab attribute convention.
- E2E fixture: correct `isDocusaurus` port detection from `"3000"` to `"3003"`.

## [[0.1.0](https://github.com/open-resource-discovery/mcp-server-card-ui/releases/tag/v0.1.0)] - 2026-05-28

### Added

- Standalone IIFE bundle for CDN / script-tag embedding with CSS layer stripping
- OAuth2 client-credentials and authorization-code (PKCE) authentication flows
- Auto-authentication retry on 401/403 using environment-configured strategies
- Predefined server selector with ORD-based discovery support
- Markdown rendering for prompt results and tool descriptions
- Extensions section in server overview (links rendered as clickable URLs)
- Raw HTTP log viewer for inspecting MCP JSON-RPC traffic
- Playground environment configuration via `VITE_*` env variables
- Prompt execution support alongside tool calls in functions panel
