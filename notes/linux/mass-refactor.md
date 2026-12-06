---
{
    "title": "Useful commands for mass-refactoring",
    "date": "2026-12-06T01:42:32+01:00",
    "type": "notes",
    "taxonomies": {
        "tags": ["linux", "shell"]
    }
}
---

This page contains some useful commands for doing mass-refactoring from the terminal. If you plan to use any of these commands, I would strongly recommend making aliases as needed, since some of these commands can be a bit verbose.

{{ page.table_of_contents }}

## Locate and replace

```bash
# Replacing in files found by content
rg --files-with-matches 'pattern' | xargs sed -Ei 's/a/b/g'
# Replacing in files found by content (grep variant)
# -r: equivalent to -d recurse (functionally at least), makes it behave like `rg`
grep -r --files-with-matches 'pattern' | xargs sed -Ei 's/a/b/g'

# Replacing in files based on filename matches
find . -type f -regex 'whatever' | xargs sed -Ei 's/a/b/g'
```

### `find`

Find is really powerful, but a pain in the ass to use. Beware of relative return paths

```bash
# Exact name (file)
find . -type f -name "whatever"
# Partial name (file)
find . -type f -regex "whatever.*"
# use -type d for directories
```

At least on arch, the zsh completions for `find` are really fucking good, and actually shows everything, including options for flags like `-type`. It's certainly useful.


## Pattern-renaming files

I used to have a for loop for this, but `file-rename`/`perl-rename` seems to be solid:
```bash
# pass -n for debugging
perl-rename -n "s/a/b/" -- *
# Committing to the bit
perl-rename "s/a/b/" -- *
```

Note: many file explorers do ship with functionality like this, but that doesn't seem to work well for recursive trees.


