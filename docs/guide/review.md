# Review a branch

<!-- figure: branch -->

A mem recorded on a branch stays there until it lands, so a reviewer can check it before the merge.

## Before the merge

On the branch, list the mems it added and the ones its changes may have made stale:

```sh
m3m review origin/main...HEAD
```

Have a second agent check them, in a new session that hasn't seen the author's reasoning:

> Run `m3m review origin/main...HEAD --max-rows all`. For each mem, read every selection it names, then search beyond them for what the reason leaves out. Confirm the mem if the whole reason holds and leaves out nothing its reader would miss. If not, tell me what's wrong.

A confirmed mem shows as `confirmed` instead of `proposed`. To settle one that may be stale, [keep, restate or retire it](stale.md).

## After the merge

`m3m land` moves the branch's mems to main. Run it once the branch has merged and your local main is up to date:

```sh
m3m land <branch>
```

`m3m discard` drops the mems of a branch that will never merge:

```sh
m3m discard <branch>
```
