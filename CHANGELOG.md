# Changelog

What changed in each WebHaste release, newest first. Write entries for the
people using WebHaste (what they'll notice), not for the code.

`scripts/package-extension.ps1` turns the `[Unreleased]` section into the
new version's section when you package a release. Keep adding to
`[Unreleased]` as you work. The same text is published at
https://chromecms.com/docs/changelog.html and pasted into the GitHub Release
and the Chrome Web Store "what's new" field.

Version boundaries for 0.4.0 – 0.6.2 were reconstructed from commit dates.

## [Unreleased]

### Changed
- When posts are ready to pull from Content Porter, the count badge now also shows on the **Site Admin** button, so you can see it without opening the menu.

## [0.7.2] - 2026-12-01

### Changed
- New projects' starter `.gitignore` also ignores `.contentporter/config.json`, the token file used by Content Porter's optional Node pull script, so a token isn't committed by accident. Existing sites keep their current `.gitignore`.

### Fixed
- The **Pull from Content Porter** item sometimes didn't appear in the Site Admin menu after opening a project, even with a token saved, until you re-saved Site Settings. It now shows reliably whenever a project opens.

## [0.7.1] - 2026-11-17

### Added
- **Pull from Content Porter.** Enter your Content Porter pull token under Site Settings → Content Porter, then use Site Admin → Pull from Content Porter to bring approved blog posts into the site: the page, its images, the page properties, the menu link and the list entry. Content Porter is a separate service (contentporter.com), so you need to sign up there to get a token. Nothing is published until you Publish. The token stays on this device, not in the site folder. No Node or scripts needed, so it works on Chromebooks.

- The Insert/Edit Link dialog has **CSS classes** (e.g. `btn btn-primary` to make a link look like a button) and **Accessible label** (`aria-label`) fields, so neither needs Code view anymore.

- The link dialog warns (without blocking) when an Accessible label doesn't contain the link's visible text, which accessibility scanners flag and which breaks voice control (WCAG 2.5.3). Image-only links never warn.

### Changed
- Clicking **Edit** on a link now highlights the whole link while the dialog is open, so it's clear the edit applies to the entire link, not just the word you clicked.

### Fixed
- Lottie animations no longer fail accessibility checks ("SVG element has no accessible name"). Use the new ♿ button on a Lottie block's toolbar to enter alt text; without any it is marked decorative. Existing sites need the new `scripts/lottie-init.js` copied in by hand.

## [0.7.0] - 2026-11-07

### Added
- **Import** button: bring a Word document (.docx) into the page you have open, at the cursor. Headings, lists, tables, links, bold and italic come across as clean markup, and embedded images are saved to `assets/`. Create the page first, then import into it. For a Google Doc, use File → Download → Microsoft Word (.docx).
- The `.webhaste/compose.js` command-line tool can now check a site without rendering it: `--check-links` finds broken internal links (the same check as Check Links), and `--validate` flags mistakes in `site.config.json`, `nav.json`, `pages.json` and `redirects.json`, such as a missing template or a stale page entry. Handy for AI assistants editing the site's files directly. Publishing is still done from the editor.

### Changed
- Lottie animations now use player version 5.13.0 (was 5.12.2), with gradient and performance fixes. New projects get it automatically; an existing site keeps its current `scripts/lottie.min.js` until you replace that file with the new one.

## [0.6.7] - 2026-11-02

### Fixed
- Cloning a page now keeps the source page's template, sitemap/search exclusions, "hide from search engines" setting and header code, not just its description and language. A clone of a draft still starts as active.

### Added
- Rename or move a page from the sidebar (✎) or Page Properties. You can choose to update links to it (menus, other pages and Lists, with a reviewable list where each link can be unticked) and to redirect the old address to the new one. Untick both when you're renaming a page to build a new one at the old address.

## [0.6.6] - 2026-10-29

### Added
- Site search now covers List blocks: the text and date values of every list placed on a page are added to that page's search entry, so tables and link lists are findable. Link and image values aren't indexed.

### Fixed
- Site search no longer indexes the "🎞️ filename.json" placeholder text from Lottie animation blocks.
- New Lottie animation blocks are marked `aria-hidden`, so screen readers skip the placeholder label if the animation script doesn't load. Existing blocks keep their current markup; add `aria-hidden="true"` by hand if you want it.

## [0.6.5] - 2026-10-23

### Added
- A short first-run tour: Hasty walks you through opening a project, Site Settings, creating a page, editing, and publishing, highlighting each part of the screen. It shows once per device; replay it any time from Site Admin → Take the Tour.

## [0.6.4] - 2026-10-15

### Changed
- The rich-text toolbar now uses icon buttons (hover for the name). Alignment and list/indent are individual buttons instead of dropdowns.

### Fixed
- Live preview now shows images that a stylesheet references with a relative path such as `url("../assets/icon.svg")`; they previously showed blank.

## [0.6.3] - 2026-10-06

### Added
- **`</> Code` toolbar button** wraps the selected text in `<code>`; click inside existing code to remove it.
- **`⚓ Anchor` toolbar button** sets an ID on the paragraph or heading you're in, so links can jump to it. The Link dialog suggests the page's IDs as `#id` entries.
- **About WebHaste** dialog (Site Admin menu) shows the installed version.
- Switching projects now logs a "Switched project to …" line in the status bar history.

### Changed
- The status bar resets to "✅ Ready..." when you switch projects instead of showing the previous site's last message.
- Links inside dialogs use light colors that are readable on the dark theme.

### Fixed
- Dragging the editor/preview divider to the right could get stuck when the pointer moved over the preview. It now follows the pointer reliably.
- Headless rendering (`.webhaste/compose.js --out …`) no longer treats the deploy folder as source pages.
- New projects' `.gitignore` now ignores `.webhaste/backups/`.

## [0.6.2] - 2026-10-04

### Added
- Lists fire a `cs-list-rendered` event after rendering, for scripts that enhance the output (for example DataTables).

### Fixed
- The DataTables recipe now works in Packaged builds.
- Toolbar brand icon no longer grows too wide.
- Skills index renamed to `skills-index.json` (the Chrome Web Store rejects packages with more than one `manifest.json`).

## [0.6.1] - 2026-10-03

### Added
- Versioned skill scaffolding: projects get a `building-webhaste-site` skill (plus new agent skills) that is refreshed when WebHaste updates, without overwriting your own edits.

### Fixed
- Packaged (`file://`) builds: inline search/Lottie/List data no longer breaks pages whose text contains `</script>`.
- Packaged builds: List links and extensionless links (`/blog/my-post`) now point at the real `.html` files.

## [0.6.0] - 2026-10-01

### Added
- Optional **Templates / Styles / Scripts** tabs (Site Settings → "Enable template, style & script editing") for editing those files in code view, with live preview of template and stylesheet changes.
- The live preview keeps its scroll position as you type.

## [0.5.2] - 2026-09-30

### Added
- Lists: a "Remove all" button for entries.

### Fixed
- Lists no longer leave a placeholder class behind on rendered output.

## [0.5.1] - 2026-09-29

### Added
- Lists: **table** output option, import/export, and drag handles for sorting entries.

### Fixed
- False "changed elsewhere" warning while editing in Code view.

## [0.5.0] - 2026-09-28

### Added
- **Lists**: structured, repeatable content (blog indexes, directories, price lists) managed from Site Admin → Lists and displayed with a List block.

## [0.4.0] - 2026-09-24

### Added
- **Redirects**: 301/302 rules from Site Admin → Redirects, published as a `_redirects` file for Cloudflare Pages and Netlify.
- **Link checking**: the Menu editor flags broken internal links as you type, and Site Admin → Check Links scans the whole site.
- Creates new Site Settings dropdown in toolbar, which consolidates
Settings, Menus, Redirects and Check Links into one dropdown

### Fixed
- Redirects now take effect on Cloudflare Direct Upload publishes.


## [0.3.3] - 2026-09-21

### Added
- Interface updates, including tweaks to colors and button hover styles.

### Fixed
- Includes Google Sans font as part of package to remove external call to Google Fonts.


## [0.3.2] - 2026-09-18

### Added
- Editor Support and front-end JS needed to display Lottie Animations
- Added schemaMarkup support, which can be added automatically to site homepages; support for Organization or LocalBusiness variants.
- Created new Max Size option in site settings; Extension now resizes images larger than 1920px on their longest edge (or whatever value set in Site Settings).

### Fixed
- Added mask on locked editor blocks to prevent errant clicks
- Update SKILL.md and CLAUDE.md to better document /assets, /elements and /scripts folder structure


## [0.3.1] - 2026-09-11

### Added
- Per-page header scripts, support for OpenGraph/Twitter tags

### Fixed
- Reworded Deployment dropdown wording for clarity


## [0.3.0] - 2026-09-04

### Added
- Editor support for HTML tables, ability to edit directly in visual view
- Improve pasted content scrubbing
- Add Packaged deployment option for self-contained sites or local previewing


## [0.2.4] - 2026-09-03

### Added
- Hide/show toggle for preview pane, allowing editor pane to use majority of screen on smaller devices
- Include search markup by default in simple-layout.html
- styles.css now scaffolded by default, includes starter CSS for search box
- Added more emojis to editor, because why not?

### Fixed
- Added viewport tag on simple-layout.html to fix mobile display


## [0.2.3] - 2026-09-01

### Added
- Special characters/emojis dialog to editor, now includes commonly used characters and emojis
- Ability to lock a div or block from edits in editor pane


## [0.2.2] - 2026-08-28

### Added
- SKILL.md created for "building a WebHaste Site," which expands upon what CLAUDE.md includes


## [0.2.1] - 2026-08-27

### Added
- Page Properties now has a Template dropdown that can be used to override the site-wide template; useful for blogs or section-specific pages.
- Page Sidebar now shows green/gold when a page has not been published or has been modified.
- Creates a .webhaste/publish-state.json to track per-page publishing status
- File view, editor and preview panes are now drag-resizable

### Fixed
- Remove duplicate entries in Recent Projects list


## [0.2.0] - 2026-08-24

### Added
- Site Search index now generated at deployment, scaffold lunr.js and search.js for front-end display
- Page Properties now allows pages to be excluded from site search, from the sitemap.xml or rendered with a noindex tag

### Fixed
- Updates documentation and CLAUDE.md for new search feature


## [0.1.4] - 2026-08-17

### Added
- Ability to clone pages


## [0.1.3] - 2026-08-14

### Added
- Support for collapsible folders in files panel

### Fixed
- Path issue in sitemap.xml generation


## [0.1.2] - 2026-08-12

### Added
- Support Tailwind CSS generation at project scaffold
- More editor blocks available
- Now scaffolds and deploys robots.txt and 404.html by default

### Fixed
- Significant refactors to compose/editor scripts
- Fix project deployment creds being lost when switching projects


## [0.1.1] - 2026-08-10

### Added
- Language localization added for entire sites and individual pages
- Added {lang} template token
- Ability to remove or edit existing links in editor

### Fixed
- Remove auto inclusion of scaffolded CSS libs, now favors CDN calls for frameworks (addresses Google policy issue)


## [0.1.0] - 2026-07-27

### Added
- Initial release and Chrome Web Store submission