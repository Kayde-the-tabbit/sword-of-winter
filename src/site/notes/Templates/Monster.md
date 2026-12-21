---
{"dg-publish":true,"permalink":"/templates/monster/","ctime":"2026-12-05T11:37:14.951-05:00","mtime":"2026-12-21T09:52:21.527-05:00","dg-note-properties":{"created":null,"tags":null,"type":null,"race":null,"class":null}}
---

# Description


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


