# What your agent sees

Your agent gets reasons as it works, without asking for them.

| When it                        | It sees                                                              |
| ------------------------------ | -------------------------------------------------------------------- |
| Starts a session               | A reminder to use m3m, and a count of what is still open.            |
| Reads a file                   | The reasons on what it read, or a count where there are many.        |
| Edits a file                   | The mems that [may now be stale](stale.md).                          |
| Clears or compacts its context | The next read shows its reasons again.                               |
| Pushes a branch                | The mems on it that still need [a review](review.md).                |

m3m never stops a read, an edit or a push. Your agent decides what to do with what it sees.

## Check your own commits

To get the same check on commits you make yourself, run this once in each clone:

```sh
m3m hook install
```

Git then lists the mems that a commit may make stale, and the commit still goes through. This needs Git 2.54 or later.
