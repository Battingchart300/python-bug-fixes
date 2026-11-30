
# Python Bug Fixes

I kept hitting the same three Python bugs, so I wrote them down as small runnable examples. Each one has the broken version and the fixed version — run the broken one to see the bug happen, then the fixed one to see it work.

Each bug has its own folder with two files:

| File | What it is |
| --- | --- |
| `broken.py` | The buggy version — run it and see the bug happen |
| `fixed.py` | The fixed version — run it and see the correct result |

## Bugs

| Folder | Bug | In short |
| --- | --- | --- |
| `mutable-default-arg/` | Mutable default argument | `def f(x=[])` shares one list between all calls |
| `late-binding-closures/` | Late binding closures | A `lambda` in a loop sees the last loop value, not the one from its own round |
| `modifying-list-while-iterating/` | Modifying a list while iterating | Deleting from a list while looping over it skips elements |

## How to use it

Run the broken version first — seeing the bug is the point.

```bash
# See the bug happen
python mutable-default-arg/broken.py

# See the fix work
python mutable-default-arg/fixed.py
```

## License

MIT — see `LICENSE`.

Made by PTS6845 — https://battingchart300.github.io
