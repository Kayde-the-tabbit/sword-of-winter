---
{"dg-publish":true,"permalink":"/np-cs/dr-mazatosh-aka-tosh/","ctime":"2026-12-21T08:00:51.971-05:00","mtime":"2026-12-21T09:42:26.033-05:00","dg-note-properties":{"created":"<% tp.date.now(\"YYYY-MM-DD\") %>","tags":null,"type":null,"race":null,"class":null}}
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
