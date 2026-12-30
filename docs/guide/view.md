# See your mems on one page

`m3m view` draws your workspace's mems on one page and opens it in your browser:

```sh
m3m view
```

Your files stand around a ring, grouped by source and by folder. A source is a repository, a Linear team or a marked folder. Each line is a mem, between the files it ties together.

<!-- figure: view-demo -->

Use the page to:

- **See what a file or folder rests on.** Choose it to see its mems, and what it works with most.
- **See what runs between two places.** Choose both, such as your docs and your GitHub issues, and only the mems between them stay.
- **Find what may be stale.** Choose **Drifted** under the ring, then open a mem to see [what changed](stale.md).
- **Go back to a day.** The bars under the ring show how many mems were proposed, confirmed and retired each day. Choose one to see your mems as they stood by the end of that day, with the ones that changed on it lit.
- **See how a mem got here.** Open it to read its history: when it was proposed, confirmed, updated or landed. "After a change" means that the content under it had changed or moved by then.

You can choose a place on the ring or in the list of sources beside it. Search finds a mem by the words of its reason, a file's name or an issue's number.

The page shows your mems as they stood when you ran the command. Run it again for a newer one.

It's one file on your machine, and it loads and sends nothing. It holds the reasons and the content they rest on, so share it only with someone who may read both.
