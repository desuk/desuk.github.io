# Notes for agents working on this repo

## Markdown line breaks in content/*.md

A single newline between two lines of text does *not* produce a line
break in the rendered page — Markdown joins them into one paragraph
with just a space between. This has caused entries to render as one
run-on line (e.g. a venue line immediately followed by an "Info: ..."
line).

To keep lines visually separate, either:
- put a blank line between them (splits into separate paragraphs), or
- end the line with two trailing spaces (forces a hard line break).

When adding or editing gig/event listings, check that each line that's
meant to stand on its own actually has one of the above - a bare
newline is not enough.
