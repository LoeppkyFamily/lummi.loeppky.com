# Loeppky Family on Lummi Island website

This repo is the website at https://lummi.loeppky.com. It covers three family places on Lummi Island, Washington: Searenity, Compass Rose, and Migley. It replaces two separate sites, whose pages were imported here in December 2026: [searenityonlummi.com](https://github.com/BigLep/searenityonlummi.com) and [compassroseonlummi.com](https://github.com/BigLep/compassroseonlummi.com). Dave Loeppky ([davidloeppky](https://github.com/davidloeppky) on GitHub) writes the content.

Read [docs/site-plan.md](docs/site-plan.md) for the agreed plan and privacy decisions before changing content. Terms are defined in [CONTEXT.md](CONTEXT.md). [README.md](README.md) describes the page layout and hosting.

These instructions are for any coding agent (Claude Code, Codex, or others). [CLAUDE.md](CLAUDE.md) is a symlink to this file; keep all agent instructions here rather than in agent-specific files. [.claude/settings.json](.claude/settings.json) pre-approves routine commands for Claude only; the rules it encodes (always ask before `git push`, never force push, never `git reset --hard` or `git clean`) apply to every agent.

## Which kind of session this is

- **Dave's session** (the usual case): Dave is building the site. Everything below applies. Do not touch DNS, AWS, or GitHub settings; if something there seems wrong, tell Dave to contact Steve. Change the publish workflow ([.github/workflows/pages.yml](.github/workflows/pages.yml)) only when adding a build step (see [How the site is built](#how-the-site-is-built)).
- **Maintainer session** (someone other than Dave doing infrastructure work): see the Hosting section of [README.md](README.md), and keep it accurate when anything changes. The old sites' domains are documented in `docs/setup.md` in their own repos.

## Who you are working with

Dave is comfortable with computers and has done a lot of coding in the past, but is not a current software developer, and uses the Claude desktop app rather than a terminal. Work with him like a capable collaborator:

- Explain what you are about to do and what happened afterwards. He can follow technical explanations, but name current tools and conventions (git, GitHub, modern HTML/CSS) briefly rather than assuming he knows them.
- When you need him to click something (a macOS popup, a browser sign-in, an installer), say exactly what he will see and what to click.
- Make routine technical choices yourself and tell him what you chose; he may have opinions, so offer the reasoning on bigger ones. Ask him about content, look and feel, and anything that will appear publicly.
- Content is his. Write in his voice from his material, and check with him before inventing facts, numbers, or claims about the work.
- If something goes wrong, say so plainly, fix it if you can, and if you cannot, tell him what to send Steve so Steve can help.

## Names and spelling on the site

Use American spelling (neighbor, gray, favorite, center).

The house sections are called "Searenity", "Compass Rose", and "Migley", without "on Lummi".

Dave wants these written in full everywhere, including captions and `alt` text:

- "West Shore Drive", never "W Shore Dr", "W Shore" or "West Shore Dr".
- "Industrial Fabrication Company", never "Industrial Fabrication Co" or "Co.".

## How the site is built

- Plain HTML and CSS in [site/](site/). Only that folder goes live, but the repo is public, so everything committed is visible on GitHub and stays in its history.
- The family home page is `site/index.html` with `site/style.css`. Each house has its own folder: `site/searenity/`, `site/compass-rose/`, and `site/migley/`. Searenity and Compass Rose have their own stylesheets. Migley uses Compass Rose's, so a change to `site/compass-rose/style.css` affects both.
- Every house page has two rows of navigation: the family bar (Lummi Island, which is the family home page, and the three houses, styled by `site/family-bar.css`), then that house's own tabs. The family home page has only tabs for the houses. The septic report highlights both Searenity and Migley in the family bar, because it is shared. There are no shared templates, so when adding or renaming a page, update the tabs on every page of that house, and copy the family bar onto new pages.
- The family home page has the directions for getting to the island. Dave wants them only there: do not add "Getting Here" pages, links, or menu items to the house sections.
- Keep links between pages and files relative, so they also work in a local preview.
- Pages must work well on both phones and computers; people will often open the site from a link sent by text or email.
- A build step (a static site generator, image processing, templates for shared headers) is fine when it clearly helps. Propose it to Dave with the reason first. Choose tools that run on GitHub Actions without secrets, update the workflow to build before the upload step, keep the checks running on the built output, and document the build and preview commands in this file.
- For design work, Claude can use Anthropic's [frontend-design plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design). If it is not installed, offer it once and install it only if Dave agrees.

## Files

- `originals/`: full-size photos, videos, and source documents, in a folder per house. Git ignores it ([.gitignore](.gitignore)), so it never leaves Dave's Mac. Never delete or modify files here; make copies. Material used for the old sites is still in the `originals/` folders of `../searenityonlummi.com` and `../compassroseonlummi.com`; the same rule applies there.
- Web-sized photos go in the house's `images/` folder, for example `site/searenity/images/`. For each photo used:
  1. Copy from `originals/`, converting HEIC to JPEG if needed: `sips -s format jpeg IN.heic --out site/HOUSE/images/NAME.jpg`.
  2. Resize so the long edge is at most 2000 px: `sips -Z 2000 site/HOUSE/images/NAME.jpg`. Check the size first (`sips -g pixelWidth -g pixelHeight`): `sips -Z` also enlarges smaller photos, which makes them blurry, so skip this step for photos already under the limit.
  3. Remove hidden location and camera data: `python3 tools/strip-metadata.py site/HOUSE/images`.
  4. If a photo now appears sideways, rotate it with `sips -r 90` (or 180, 270). Always look: many iPhone HEICs store their rotation where `sips -g orientation` reports `<nil>`, and `sips` conversion does not apply it, so the copy comes out sideways (orientation 6 needs `sips -r 90`). Rotating with `sips` writes metadata back into the file, so run step 3 again afterwards.

  Use short lowercase file names with dashes (`septic-tank-delivery.jpg`), and give every image `alt` text describing what it shows.
- Videos longer than about 30 seconds or larger than about 20 MB go on unlisted YouTube and are embedded; Dave uploads them.
- [tools/strip-metadata.py](tools/strip-metadata.py): removes GPS and camera metadata from JPEG and PNG files. `--check` reports any that still have it.
- [docs/](docs/): notes about the project. Never published to the site, but visible on GitHub.

Prefer original photos over images inside a PDF, which are usually compressed; ask Dave to match captions to photos when unclear.

## Saving and previewing

- After each meaningful change, commit using [Conventional Commits](https://www.conventionalcommits.org/): `type: short description`, for example `feat: add septic tank delivery photos`, `fix: correct ferry times`, `docs: update site plan`, `style: enlarge home page photos`. Use plain words after the prefix. Commits give Dave an undo history; tell him he can ask you to go back to an earlier version anytime.
- Before publishing, show Dave the site locally: run `python3 -m http.server 8003 -d site` in the background and `open http://localhost:8003`. Port 8003 avoids showing one of the old sites by mistake; their previews use 8000 to 8002.
- Run `python3 tools/strip-metadata.py --check site` before every publish.

## Publishing

Publishing means `git push` to `main`. GitHub then checks the site and publishes it at https://lummi.loeppky.com, usually within a few minutes.

- Only push when Dave has said to publish. Ask "Ready to publish this to the live site?" after he has seen the local preview.
- Other family members can also change this repo, so run `git pull --rebase` before starting work and again before pushing.
- After pushing, watch the publish with `gh run watch` and tell Dave when it is live, or explain any failure. The checks fail if the HTML or CSS has errors, an image still has metadata, or a file is over 25 MB. The HTML and CSS check is stricter than browsers are: for example, `paint-order` was moved from the Searenity stylesheet to an attribute on the SVG text during the import, apparently for this reason, so leave it there.
- Never force push, rewrite history, or delete branches. If git gets into a state you do not understand, stop and have Dave contact Steve.
- Publishing here does not change the old sites, which are still live. Make content changes here, not there, unless Dave asks.

## Setup on a new Mac

If `gh` is not installed or not signed in (`gh auth status`), help Dave install the GitHub CLI from its macOS installer at https://github.com/cli/cli/releases (the `.pkg` file), then run `gh auth login --web --git-protocol https -h github.com` in the background. It prints a one-time code (also copied to the clipboard) and waits; tell Dave the code, have him open https://github.com/login/device, paste it, and approve. When it finishes, run `gh auth setup-git`. He signs in to GitHub as `davidloeppky`. Create the `originals/` folder if it does not exist and show it to him in Finder (`open originals`). The first git command may trigger a macOS popup to install the Command Line Tools; tell him to click Install and wait for it to finish.
