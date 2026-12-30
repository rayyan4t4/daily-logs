# Tech tip — 2026-12-30

## Find which commit introduced a bug with `git bisect`

Instead of reading through history by hand, let git binary-search it:

```bash
git bisect start
git bisect bad          # current commit is broken
git bisect good <sha>   # a commit you know worked
```

git checks out the middle commit; test it, then mark it `good` or `bad`.
Repeat until git prints the first bad commit. Finish with:

```bash
git bisect reset
```

For a fully automatic run, hand it a test script:

```bash
git bisect run ./test.sh
```
