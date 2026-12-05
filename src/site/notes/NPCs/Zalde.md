---
{"dg-publish":true,"permalink":"/np-cs/zalde/","ctime":"2026-12-05T10:40:27.666-06:00","mtime":"2026-12-05T11:38:02.135-06:00","dg-note-properties":{"created":"<% tp.date.now(\"YYYY-MM-DD\") %>","tags":null,"type":null,"race":null,"class":null}}
---


# Description

A Leprechaun that sells magitech trinkets. They often cost double what you'd expect...

Possibly at the Pomegranate - the Treasure Cocoon

# Lore

Sold a hand to [[NPCs/Chelson\|Chelson]] in the past for her to use.

# Notable Events


# Links to this


```base
filters:
  and:
    - file.hasLink(this.file)
    - file != this.file
views:
  - type: table
    name: Linked By
    order:
      - file.name
      - file.folder
      - file.mtime

```
