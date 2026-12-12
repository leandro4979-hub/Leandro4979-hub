# Repository Guidelines

## Project Structure

The root `README.md` provides the public [leandro4979-hub GitHub profile](https://github.com/leandro4979-hub). Edit it to update the introduction, badges, project links, or collaboration details.

- `assets/` holds the animated GIF, static PNG, and SVG graphics.
- `.github/ISSUE_TEMPLATE/` contains the idea and collaboration forms.
- `.github/workflows/profile-refresh.yml` runs weekly or on manual request.
- `blackforest-shield/` contains separate project documentation. Consult its `CONTRIBUTING.md` for Shield-specific contributions.

## Local Development and Testing

This repository has no build step, application server, automated test suite, or coverage threshold. Open `README.md` in a Markdown preview while editing, then review the rendered file on GitHub before merging.

Run these checks from the repository root.

- `git status --short` lists changed and untracked files.
- `git diff --check` flags whitespace errors in unstaged changes.
- `git diff --cached --check` checks staged changes.
- `grep -n 'PROFILE_REFRESH' README.md` checks for the refresh marker. The current README lacks it, so the workflow skips the date update. To enable updates, add a comment such as `<!-- PROFILE_REFRESH: 2026-12-11 -->`.

Check that the hero animation loads at narrow and wide widths. Follow changed badge links and verify that section links such as `#connect` reach the intended heading.

## Style and Naming

Use two spaces per YAML indentation level. Keep blank lines around Markdown headings and HTML blocks. Give images descriptive alt text and use relative paths such as `./assets/agent-orbit.svg`. Name new assets with lowercase words separated by hyphens.

## Commits and Pull Requests

Follow recent human commits with a short imperative subject such as `Animate profile hero with 3D glitch motion`. Keep unrelated asset changes separate.

In each pull request, describe the visible change, link any related issue, and list the checks performed. Include before-and-after screenshots for layout changes or a short recording for animation changes.
