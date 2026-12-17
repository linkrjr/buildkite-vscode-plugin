# GitHub Pages landing site

Type: FEATURE
Tech stack: Static HTML + CSS (no build step, no new npm dependencies), deployed to GitHub Pages by a GitHub Actions workflow

## Problem
Buildkite Pipeline Explorer is published to the VS Code Marketplace, Open VSX and GitHub Releases, but has no web page of its own. People who find it have to read a long README to understand what it does and how to install it. A short, self-contained landing page makes the extension easy to discover, evaluate and install.

## User stories
- As a developer who uses Buildkite, I can open one page and understand what the extension does within a minute, so that I can decide whether to install it.
- As a prospective user, I can install the extension from the page in one click from the store I use (VS Code Marketplace or Open VSX), or download the .vsix directly.
- As a security-conscious user, I can read how the extension handles my token and data before I connect it.
- As the maintainer, I can update the site by merging a change to main, without a release and without touching the extension.

## Acceptance criteria
- AC1: The site is published at https://linkrjr.github.io/buildkite-vscode-plugin/ and returns the landing page.
- AC2: The page shows the extension icon, the name "Buildkite Pipeline Explorer" and a one-line tagline in the first screen (hero) at a 1280×800 viewport.
- AC3: The hero has a primary "Install from VS Code Marketplace" button linking to https://marketplace.visualstudio.com/items?itemName=linkrjr.buildkite-pipeline-explorer.
- AC4: The hero has a secondary link to Open VSX at https://open-vsx.org/extension/linkrjr/buildkite-pipeline-explorer and a link to download the .vsix from https://github.com/linkrjr/buildkite-vscode-plugin/releases/latest.
- AC5: The page has a feature section with one item each for: connecting with a user token and choosing an organization; the Current project section (builds of the pipeline matching the workspace's origin remote); My Pipelines with search and load more; triggering a build (branch, message, environment variables, confirmation); and the build page with job list and live refresh of unfinished builds.
- AC6: The page shows at least two real screenshots: the sidebar (Current project and My Pipelines with build rows) and the build page. Each has descriptive alt text.
- AC7: No screenshot shows a real organization name, pipeline name, branch name, author name, commit message, commit SHA or URL from the maintainer's Buildkite org; each such value is blurred or replaced with a neutral placeholder.
- AC8: The page has a security section stating that the token is stored only in VS Code SecretStorage, Buildkite data stays in memory for the session, trigger environment values are masked and discarded after the request, and the extension writes no logs, telemetry or files containing tokens or environment values.
- AC9: The footer links to the GitHub repository and the MIT licence.
- AC10: Loading the page makes no network requests to any host other than linkrjr.github.io (checked in the browser's network panel): no analytics, trackers, web fonts, CDNs, remote scripts or remote badge images.
- AC11: The page follows the visitor's OS colour scheme: light colours when the system prefers light, dark colours when it prefers dark, with no toggle needed.
- AC12: At a 375px-wide viewport the page has no horizontal scrolling, all text is readable without zooming, and install buttons are full-width or stacked.
- AC13: All page content and links work with JavaScript disabled.
- AC14: All text meets WCAG AA contrast (4.5:1 for body text) in both light and dark schemes; images have alt text; buttons and links are reachable and visibly focused with the keyboard.
- AC15: The page has a title, a meta description, and Open Graph title, description and image tags, with the image served from the site itself.
- AC16: A push to main that changes files in the site folder deploys the site to GitHub Pages; a push to main that changes no site files does not trigger a deploy.
- AC17: The deploy can also be started manually from the Actions tab.
- AC18: The README has a link to the site near the top, and the repository's website field is set to the site URL.
- AC19: The CI and Release workflows, package.json, the extension's source and its tests are unchanged, and `npm test` still passes.
- AC20: Every link on the page resolves (no 404s) once the extension is published.

## Detailed behaviour
One page, top to bottom:

1. **Hero**: extension icon, name, tagline ("Browse, monitor and trigger your Buildkite pipelines without leaving VS Code" or similar), primary Marketplace install button, secondary Open VSX and ".vsix download" links.
2. **Screenshots**: the sidebar and the build page, captured from a running VS Code connected to the maintainer's org with all identifying values blurred or replaced. Shown at a readable size; on narrow screens they scale down to fit the width.
3. **Features**: the five items listed in AC5, each a short heading and one or two sentences, optionally with a codicon-style glyph drawn locally (inline SVG), never loaded remotely.
4. **Security**: the four points in AC8, in plain words, plus "the build page loads no remote content".
5. **Get started**: three steps — install, click the Buildkite icon in the Activity Bar, connect with a user API token (link to Buildkite's API access token page) and pick an organization.
6. **Footer**: GitHub repository, MIT licence, "Not affiliated with Buildkite" note.

States: the page is static, so there is no loading, empty or error state. If an image fails to load, its alt text describes it. With JavaScript disabled the page is fully usable (no JavaScript is required at all).

Theme: colours drawn from the extension icon; system font stack (no web fonts). Light and dark variants switch automatically from the visitor's OS setting.

Screenshot capture: the maintainer supplies the connected session (runs the capture or provides access). Identifying values are redacted before the images are committed; unredacted originals are never committed, including in history.

## Access and permissions
Public, read-only page; anyone can view it. Only the maintainer's merges to main publish changes. The deploy workflow needs only the permissions GitHub Pages deployment requires and no secrets.

## Business rules
- No third-party requests of any kind (AC10).
- No new npm dependencies and no build step; files are published as written.
- Only images and files that are part of the site are published; the rest of the repository is not.
- Content facts (features, security claims) must match the current README; the README remains the full documentation.

## Scope
- In scope: the landing page, its images and styles, redacted screenshots, a GitHub Pages deploy workflow, enabling Pages for the repository, a link in the README, and setting the repository's website field.
- Out of scope: full documentation pages, a blog or changelog page, a custom domain, analytics, live version or install-count badges, a manual theme toggle, localisation, changing the extension's homepage in its manifest.
- Must stay unchanged: the extension's behaviour and source, package.json, the CI and Release workflows, the existing README content (other than the added link).
