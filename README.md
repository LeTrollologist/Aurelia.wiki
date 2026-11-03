# Aurelia Wiki — The Luminous Archive

This package contains a themed, GitHub Wiki-ready documentation set for Aurelia.

## Contents

- 22 documentation pages
- `_Sidebar.md` navigation
- `_Footer.md` footer
- `Documentation-Style-Guide.md` editorial guidance

## Publish to the GitHub Wiki

The GitHub Wiki is a separate Git repository.

```powershell
git clone https://github.com/LeTrollologist/Aurelia.wiki.git
cd Aurelia.wiki
```

Copy the `.md` files from this package into the cloned wiki directory. Review the diff, then publish:

```powershell
git add .
git commit -m "Rebuild Aurelia wiki as The Luminous Archive"
git push origin master
```

If the wiki repository uses `main` instead of `master`, push to `main`.

## Important

This is a content package, not a live publication. It does not overwrite existing wiki pages until you copy the files into the wiki repository and push them.

The repository README currently documents v3.0.0. The current `ROADMAP.md` contains a few status entries that lag behind the README; the Roadmap wiki page calls out that mismatch rather than silently repeating stale status.
