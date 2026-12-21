---
{"dg-publish":true,"permalink":"/templates/default-basic/","ctime":"2026-12-05T11:26:29.409-05:00","mtime":"2026-12-21T09:52:17.413-05:00","dg-note-properties":{"created":null,"tags":null,"type":null}}
---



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
