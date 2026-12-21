---
{"dg-publish":true,"permalink":"/templates/lore-entry/","ctime":"2026-12-05T12:37:03.963-05:00","mtime":"2026-12-21T09:52:11.618-05:00","dg-note-properties":{"created":null,"tags":null,"type":null,"race":null,"class":null}}
---

#Lore
# Lore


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
