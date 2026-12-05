---
{"dg-publish":true,"permalink":"/monster-log/cryoblaz-lv-2/","ctime":"2026-12-05T11:15:20.252-06:00","mtime":"2026-12-05T11:35:42.716-06:00","dg-note-properties":{"created":"2026-12-05","tags":null,"type":null,"race":null,"class":null}}
---

# Description

Ratlike humanoides with icicle-like spines protruding from their backs! They brandish crude swords as they hiss at you angrily!

![Pasted image 20261205112152.png](/img/user/Media/Pasted%20image%2020261205112152.png)
# Lore

# Data

Level 2
5 senses + Darkvision
Human intelligence
2 Soulscars
Evade 3
Acc 3
Fort 3
Will 2
Dam 2d6+2
Def 5
HP 20
MP 9

Weakness Fire damage +3

Abilities

Immune to water / ice

Ice crystal stance
As a minor action, for 1 round, it can use 3 MP to increase damage by +2 and make the damage water / ice
On phsical attacks, regardless of whether it is hit, the attack receives 1 point of water / ice damage.

Fragile Loot
If the creature received fire damage at any time, loot rools will receive -2 modifier.
 
# Notable Events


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

