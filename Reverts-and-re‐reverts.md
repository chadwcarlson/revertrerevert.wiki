This wiki provides some explanation for the dummy code in this repo (https://github.com/chadwcarlson/revertrerevert).

> [!NOTE]
> You can view the full commit history [here](https://github.com/chadwcarlson/revertrerevert/commits/master/).
> If you want to replicate these steps, the original state of the repo is on the [`reset` branch](https://github.com/chadwcarlson/revertrerevert/tree/reset).

Here's a simple demonstration for what we've seen in our documentation.

- The public docs are in state X
- For some reason, we need to revert a specific commit
- Later on we wish to re-introduce that same commit

## Initial state

I've created a simple repository with two commits, that contain some docs on our _explicit relationships_.

It contains two commits:

- [`125da84 - add explicit rel def.`](https://github.com/chadwcarlson/revertrerevert/commit/125da84d968cfb8038ab45679821a4296b6f05a1)
- [`2f5eb33 - Initial commit`](https://github.com/chadwcarlson/revertrerevert/commit/2f5eb331b5f450589860d4efd20dbfc5ae8b95b4)

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33 - Initial commit"
    commit id: "125da84 - add explicit rel def."
```

```bash
$ git branch
* master
$ git log
commit 125da84d968cfb8038ab45679821a4296b6f05a1 (HEAD -> master, origin/master, origin/HEAD)
Author: chadcarlson <chad.carlson@platform.sh>
Date:   Fri Jan 5 11:13:08 2024 -0500

    add explicit rel def.

commit 2f5eb331b5f450589860d4efd20dbfc5ae8b95b4
Author: Chad Carlson <chadwcarlson@users.noreply.github.com>
Date:   Fri Jan 5 11:04:31 2024 -0500

    Initial commit
```

## First PR

I update those explicit relationship definitions to use the new _simplified relationships_:

```bash
$ git checkout -b simplified-rel
```

> [!NOTE]
> If you run `git log` again, you'll see the same output as there was for `master`. Really, there isn't such a thing as a branch, merely that the name `master` and `simplified-rel` are both pointers that both point to commit `125da84`.

So we can then make a change to the docs.

```bash
$ git add .
$ git commit -m "simplied rels."
[simplified-rel cdc9441] simplied rels.
 2 files changed, 11 insertions(+), 14 deletions(-)
$ git push origin simplified-rel
Enter passphrase for key '/Users/chadcarlson/.ssh/id_rsa': 
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 12 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 600 bytes | 600.00 KiB/s, done.
Total 4 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
remote: 
remote: Create a pull request for 'simplified-rel' on GitHub by visiting:
remote:      https://github.com/chadwcarlson/revertrerevert/pull/new/simplified-rel
remote: 
To github.com:chadwcarlson/revertrerevert.git
 * [new branch]      simplified-rel -> simplified-rel
chadwcarlson $ git log
commit cdc94416c007a8864419dbfd07570b6ce47fbb25 (HEAD -> simplified-rel, origin/simplified-rel)
Author: chadcarlson <chad.carlson@platform.sh>
Date:   Fri Jan 5 11:54:48 2024 -0500

    simplied rels.

commit 125da84d968cfb8038ab45679821a4296b6f05a1 (origin/master, origin/HEAD, master)
Author: chadcarlson <chad.carlson@platform.sh>
Date:   Fri Jan 5 11:13:08 2024 -0500

    add explicit rel def.

commit 2f5eb331b5f450589860d4efd20dbfc5ae8b95b4
Author: Chad Carlson <chadwcarlson@users.noreply.github.com>
Date:   Fri Jan 5 11:04:31 2024 -0500

    Initial commit
```

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    branch simplified-rel
    checkout simplified-rel
    commit id:"cdc9441 - simplied rels."
```

So we have

- The pull request [PR #1](https://github.com/chadwcarlson/revertrerevert/pull/1)
- Containing [one commit](https://github.com/chadwcarlson/revertrerevert/pull/1/commits), [cdc9441](https://github.com/chadwcarlson/revertrerevert/pull/1/commits/cdc94416c007a8864419dbfd07570b6ce47fbb25)
- Changing [two files](https://github.com/chadwcarlson/revertrerevert/pull/1/files)

Then with a merge:

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    branch simplified-rel
    checkout simplified-rel
    commit id:"cdc9441 - simplied rels."
    checkout master
    merge simplified-rel id: "1c7a967 - Merge pull request #1"
```

```bash
$ git checkout master
$ git pull origin master
$ git log
commit 1c7a967c4a1fd5abc435cb6087c7769f315f0afd (HEAD -> master, origin/master, origin/HEAD)
Merge: 125da84 cdc9441
Author: Chad Carlson <chadwcarlson@users.noreply.github.com>
Date:   Fri Jan 5 12:08:15 2024 -0500

    Merge pull request #1 from chadwcarlson/simplified-rel
    
    Update to use simplified rels

commit cdc94416c007a8864419dbfd07570b6ce47fbb25 (origin/simplified-rel)
Author: chadcarlson <chad.carlson@platform.sh>
Date:   Fri Jan 5 11:54:48 2024 -0500

    simplied rels.

commit 125da84d968cfb8038ab45679821a4296b6f05a1
Author: chadcarlson <chad.carlson@platform.sh>
Date:   Fri Jan 5 11:13:08 2024 -0500

    add explicit rel def.

commit 2f5eb331b5f450589860d4efd20dbfc5ae8b95b4
Author: Chad Carlson <chadwcarlson@users.noreply.github.com>
Date:   Fri Jan 5 11:04:31 2024 -0500
```

Notice that the [merge commit `1c7a967`](https://github.com/chadwcarlson/revertrerevert/commit/1c7a967c4a1fd5abc435cb6087c7769f315f0afd) has two parents: the previous commit `125da84` _and_ `cdc9441`, what was added in the PR. 

This is the default behavior for Git, but as GitHub shows on accepting/merging a PR, not the only option:

![](https://private-user-images.githubusercontent.com/5473659/294565056-5ebc8c04-10b6-45ed-a4b3-e4c51f990a9f.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDQ0NzU1MTYsIm5iZiI6MTcwNDQ3NTIxNiwicGF0aCI6Ii81NDczNjU5LzI5NDU2NTA1Ni01ZWJjOGMwNC0xMGI2LTQ1ZWQtYTRiMy1lNGM1MWY5OTBhOWYucG5nP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDEwNSUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDAxMDVUMTcyMDE2WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MzA1OTU4MDc5NzhlY2Q2OWM3ZDM0MGFkMWZhZmY4MzMwZGIzNTQ0ODQzNDkzYjVmODEwOWMzNjRjMzc1MmNlNSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.vquAPo7FuF6GN3c1zogcMTbhGfihx1GeaaGcD7q3RUE)

**Squash and merge:** If a PR contains 5 commits, the commit history would be rewritten such that the changes in those 5 commits would be combined into a single commit `XXXXXXX`. Then, instead of a merge commit attaching `XXXXXXX` to the base branch, `XXXXXXX` is added directly to the base branch. If we took a look at `git log` for `master`, the history would effectively look like

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    commit id:"XXXXXXX - squash commit."
    commit id: "1c7a967 - Merge pull request #1"
```

Instead of

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    commit id:"cdc9441 - simplied rels."
    commit id: "YYYYYY - typo change prior to merge"
    commit id: "1c7a967 - Merge pull request #1"
```

**Rebase and merge** is similar, just without the squash. So if our PR contained `cdc9441` and another commit `YYYYYY`, after the merge we'd get.

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    commit id:"cdc9441 - simplied rels."
    commit id: "YYYYYY - typo change prior to merge"
```

This is just an aside, but important depending on how you merge a PR and how it needs to be reverted. Namely, reverting a merge commit and squash and merge strategy is a bit simpler than the rebase and merge if a PR contains many commits.

As an example (say that after PR#1 is merged, we merge [PR#2](https://github.com/chadwcarlson/revertrerevert/pull/2)) using the rebase merge option, our history (`git log` on `master`) becomes:

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    commit id:"cdc9441 - simplified rels."
    commit id: "1c7a967 - Merge pull request #1"
    commit id: "85c218b - Update README.md"
```

So even though we get a new commit hash for the merge ([85c218b](https://github.com/chadwcarlson/revertrerevert/commit/85c218b0d72ca42ca81e8d5e3d2b002313f5cdb2)), it only has one parent and does not appear the same was as the separate merge commit `1c7a967` did. There is only one commit for this merge, not two. (You can verify this history with `git pull origin master` and `git log`).

## Revert

In GitHub I can go to [PR#1](https://github.com/chadwcarlson/revertrerevert/pull/1) and click the **Revert** button on my merge commit activity (`chadwcarlson merged commit 1c7a967 into master 29 minutes ago`). This will:

- Create [PR#4](https://github.com/chadwcarlson/revertrerevert/pull/4)
- Containing one commit [566fc73](https://github.com/chadwcarlson/revertrerevert/pull/4/commits/566fc73bbc1ab1c924c6ce7a022b3131629a50d9)

We can replicate this locally in two ways. Either by:

- reverting the commit containing the changes to the files - https://github.com/chadwcarlson/revertrerevert/pull/5
- reverting the merge commit that attached ^that commit to `master` - https://github.com/chadwcarlson/revertrerevert/pull/6

Since we used a merge commit strategy and only included one commit in that PR, the resulting PRs are equivalent. This may not be the case for all merge strategies, however. 

PRs 4, 5, 6 are equivalent. Let's merge [PR#6](https://github.com/chadwcarlson/revertrerevert/pull/6) (which will be our most common strategy in most cases) and close the rest. On my side, at least, GitHub recommends the **Rebase and merge** strategy to merge PR6.

Running `git log` from a fresh pull of `master` shows the following commit history:

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'default', 'gitGraph': {'showBranches': true, 'showCommitLabel':true,'mainBranchName': 'master'}} }%%
gitGraph
    commit id: "2f5eb33"
    commit id: "125da84"
    commit id:"cdc9441 - simplified rels."
    commit id: "1c7a967 - Merge pull request #1"
    commit id: "85c218b - Update README.md"
    commit id: "2d26773 - Revert 'Merge pull request #1'..."
```

## Reverting the revert

Now we can use everything we've already done to create a PR that reverts our revert.

```bash
$ git checkout master
$ git pull origin master
$ git checkout -b revert-revert
$ git revert -m 1 2d26773
$ git push origin revert-revert
```

The result is:

- A PR now opened (https://github.com/chadwcarlson/revertrerevert/pull/7)
- With a single commit that reverts our just merged revert commit (https://github.com/chadwcarlson/revertrerevert/pull/7/files)
- All of which is identical to the original PR (https://github.com/chadwcarlson/revertrerevert/pull/1)

We can hold onto this PR until we're ready to make explicit relationships changes live again.

## Example 1: The White Labels Strike Back!

You shared an example where:

- I opened a PR that vendorized our configuration examples (https://github.com/platformsh/platformsh-docs/pull/3360)
- Thomas opened a follow-up PR that reverted my changes (https://github.com/platformsh/platformsh-docs/pull/3370)
- Thomas followed up again with another PR that reverted his revert (https://github.com/platformsh/platformsh-docs/pull/3371) to re-introduce the vendor configuration changes

From what we've gone through so far

- My PR introduced the merge commit [`83a02bd`](https://github.com/platformsh/platformsh-docs/commit/83a02bdcd046f4a140a4197b5a9a706f2e447407)
- Thomas forked `platformsh-docs` in his namespace `thomasdiluccio`, created the branch `revert-3360`, reverted `83a02bd` and pushed to create the PR (`git checkout -b revert-3360 && git revert -m 1 83a02bd`). This merged PR resulted in the merge commit [`978dbff`](https://github.com/platformsh/platformsh-docs/commit/978dbfff6e988529966a949fbf9ca9f07322e125).
- Thomas, still from his fork, created the branch `rework-3360`, reverted his `978dbff` and pushed to create the PR (`git checkout -b rework-3360 && git revert -m 1 978dbff`). This resulted in the final PR, which was at some point merged to re-introduce the vendorized configuration.

## Example 2: Reverting simplified relationships

Ori's current example is only slightly different. That is, he's creating a revert-revert PR and the revert PR at the same time before the revert PR is merged.

- You opened [#3560](https://github.com/platformsh/platformsh-docs/pull/3590) to document simplified relationships. This resulted in the merge commit [`42b8984`](https://github.com/platformsh/platformsh-docs/commit/42b8984a427c5c3c044883675081bd1f23e02f61).
- Ori opened [#3664](https://github.com/platformsh/platformsh-docs/pull/3664) to revert that PR (reverting merge commit `42b8984`)
- Ori simultaneously opened [#3665](https://github.com/platformsh/platformsh-docs/pull/3665) to revert #3664 even before its been merged. Looking at the [commits](https://github.com/platformsh/platformsh-docs/pull/3665/commits), this PR effectively re-creates a rebase merge request for the anticipated revert (i.e. it contains his un-merged revert commit AND the original simplified relationship commit it reverts).

We can make the history a little cleaner and more intuitive by merging #3664 and potentially reopening a re-revert PR to follow-up. 

Hope this helps!
