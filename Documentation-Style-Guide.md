# Documentation Style Guide

*Keep the archive coherent.*

## Identity

- Name: **Aurelia**
- Documentation identity: **The Luminous Archive**
- Voice: precise, calm, confident, welcoming.
- Visual vocabulary: atelier, canvas, craft, motion, archive, light, pigment.
- Avoid inflated claims, marketing filler, and unsupported performance promises.

## Page structure

Prefer:

1. A short one-line subtitle.
2. A concise purpose statement.
3. Clear task-oriented headings.
4. Tables for shortcuts and option comparisons.
5. Code blocks for commands and examples.
6. Related pages at the end.

## Status language

Use explicit status labels:

- **Available:** confirmed in the current implementation.
- **Planned:** recorded as future work.
- **Deferred:** requires an architecture decision.
- **Platform-limited:** depends on the current Windows host.
- **Verify:** repository documentation is inconsistent or insufficient.

Do not describe roadmap entries as shipped features.

## Version accuracy

Before updating a page:

1. Check the current README.
2. Check the current release notes.
3. Check the relevant implementation or source documentation.
4. Check the roadmap for future work.
5. Resolve contradictions explicitly.

## GitHub Wiki conventions

- Use GitHub-flavoured Markdown.
- Use wiki page links such as `[[Installation]]`.
- Keep filenames stable after publishing.
- Update `_Sidebar.md` when adding or renaming pages.
- Keep `_Footer.md` concise.
