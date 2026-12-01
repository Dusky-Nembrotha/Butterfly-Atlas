# Butterfly Atlas

A map of Berkshire/Somerset butterfly records. `README.md` (211 lines) is the
detail; this is the part that bites.

## It is a public GitHub Pages site

Live at **https://dusky-nembrotha.github.io/Butterfly-Atlas/**, served
straight from the `Butterfly-Atlas` repo, which is **public**. Charlie
confirmed on 14 Nov 2026 that he wants it that way, so do not propose making
it private — but do remember it when adding anything to the repo: everything
here is world-readable.

## Fetch before you work — this repo diverges

Data commits land from elsewhere on a schedule ("Update butterfly data
(YYYY-MM-DD)"). On 13 Nov 2026 the local copy was **8 commits behind** with 2
local commits of its own, and a push was refused.

```bash
git fetch origin && git status
```

If it has diverged, **rebase the local commits on top** rather than merging —
the data commits are a linear series and a merge bubble in the middle of them
reads badly.

## Deploying

`deploy.sh` builds and pushes. Pages serves from the repo, so a push is the
deploy — there is no separate step and no way to stage it. Check the live URL
after pushing rather than assuming.

## The scraper

`scraper/` fetches records (Flickr and others) and writes into `data/`. It is
the slow, rate-limited part; `suspects.txt` is the list of records flagged for
a human to look at, not a bug list.
