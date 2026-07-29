# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## music_player

A git repository cloned from `github.com/isabellarose58/music_player`, branch `main`.

Per `README.md`, the goal is a music player that runs entirely in the browser — play /
pause / skip, a playlist, volume and a seek bar — built with plain HTML, CSS, and
JavaScript, with no build step or install. The README states the entry point will be
`index.html`, opened directly in a browser.

**As of this writing the repo contains only `README.md` — there is no source code yet.**
The README describes intent, not current behavior. Verify what actually exists before
relying on any of it.

There is no build system, package manager, linter, or test runner. Ask before adding
any, and keep the stated "no build step" constraint in mind — it rules out bundlers and
frameworks that require compilation.

## Isolation

This repo sits inside the `code projects` workspace folder alongside unrelated projects
(`art-doodler`, `art-doodler-extension`). `.claude/settings.local.json` here denies
reading and writing them. Do not carry over their patterns.

`.claude/settings.local.json` is gitignored — it contains machine-specific absolute
paths and should not be committed.
