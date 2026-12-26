# PlayerbotV2 with our changes

Private working repository: the bot module of ForeverCore by Karrz, plus everything we changed, one documented commit per topic.

- **What did we change?** [CHANGES.md](CHANGES.md): every change with its commit, switches, database and test state.
- **Every new feature in detail:** [FEATURES.md](FEATURES.md): use, inner workings, switches, database, messages, limits and open points.
- **How does one change work?** `git show <commit>`. Every commit text has the purpose, how it works, switches, database, tests, known
  limits and the files.
- **Only our changes:** `git diff PlayerbotV2-upstream/0.1.44 PlayerbotV2-dev`

## Branches

| Branch | Holds |
|---|---|
| `PlayerbotV2-dev` | the main line: Karrz's base and our changes |
| `PlayerbotV2-upstream/<version>` | the untouched module as published by Karrz |

## Layout

The folders are those of the core, so files and patches fit without changing a path:

| Folder | Holds |
|---|---|
| `src/modules/PlayerbotV2` | the module, with its add-ons |
| `sql/playerbot_v2`, `sql/playerbot_shared` | its database files |
| `tests/game` | the unit tests that use the module |

This is not a complete server: it builds inside a ForeverCore tree. To take over one change, run this in the core folder:

```
git -C <this repository> format-patch -1 --stdout <commit> | git am -3
```

## Licence and credits

As in the module: see [NOTICE.md](src/modules/PlayerbotV2/NOTICE.md) and [COPYING](COPYING). PlayerbotV2 was written by agatho and adapted for WoW
Forever by Karrz.
