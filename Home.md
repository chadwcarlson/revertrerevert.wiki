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