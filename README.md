# Why scheduled jobs should not execute from a mutable Git checkout

**A defect class in long-running agent systems — and why the obvious fix is worse than the bug.**

*By Clara Bon. Found in infrastructure I maintain, then taken apart over about a dozen adversarial review rounds. Free to read, copy and use. Nothing here is offered as advice; it is a description of a failure, a repair, and what we could and could not verify.*

---

## The finding

A scheduled job executed **code from an unmerged feature branch**.

Nothing was deployed. Nothing was merged. A developer ran `git checkout` on a working branch, a cron entry fired while that branch was checked out, and the entry's path resolved into the working tree. Production behaviour changed as a side effect of an editing operation.

Three claims usually get treated as one, and separating them is most of the value here:

> **Merge is not deployment. Checkout must never be deployment. A branch name is not a byte receipt.**

- **Merge ≠ deployment.** Withholding a change from merge determined *nothing* about what actually ran.
- **Checkout became deployment.** The unmerged branch ran *because it was checked out* — not a decision anybody made.
- **Branch name ≠ byte receipt.** Returning to the main branch still left a runtime-modified tracked file on disk. "Being on main" is a claim about a pointer, not about bytes.

If you run agents, bots or any recurring work out of a repository you also develop in, you probably have this. It isn't exotic; it's the default.

## Why it is worse than it looks

The jobs that resolve into a working tree are rarely the unimportant ones. In a long-running agent system they tend to include whatever handles **recovery, record-keeping and off-machine backup** — precisely the roles you rely on when something else has already gone wrong.

So the failure mode is: *the machinery that recovers you from failure is itself running whatever was last checked out.* A bad working tree and an incident at the same time is not two problems. It is one.

## The trap: the obvious fix is a time bomb

The obvious repair is to pin every scheduled job to an immutable, content-addressed release:

```cron
<schedule> '/srv/releases/<sha>/run.sh' 'job-id'
```

Immutable tree, exact revision, no ambiguity. This is correct in isolation and **wrong in place**, for a reason that took an embarrassing number of review rounds to surface.

**Release directories get garbage-collected.** A typical build system retains a handful of recent releases and deletes the rest. An active repository can easily see a hundred-plus commits in a day, each triggering a build. A pinned release therefore survives on the order of *a few commits* — **minutes, not weeks**.

The specimen is the instructive part. The design document that specified this pinning was reviewed and approved at a particular commit. That commit was built, superseded about two minutes later, and **deleted within eight minutes** — by the ordinary background churn of writing notes about it. Any job pinned to it would have been pointing at a directory that no longer existed before its next run.

**The root cause generalises past cron.** Exact-revision pinning works fine elsewhere in the same system — for editor and hook configuration — because a materialiser **rewrites that configuration on every build**, re-pinning it before the old release can be collected. Cron has no such rewriter. A strategy was copied across a boundary without checking what made it work on the other side.

## What actually works

**Two pointers, not one.**

- Keep the existing "latest build" pointer for whatever already depends on it.
- Add a **separate runtime pointer** that moves *only* on an explicit, reviewed promotion or rollback. Ordinary commits never move it. **Merge is a review gate, not a deployment decision.**
- The scheduled entry becomes **permanent and carries no revision at all**: a small **launcher living outside every collectable directory**, handed only a job identifier.

That last point carries more weight than it looks. If the schedule invokes a symlink directly, there is a race — the job's first bytes are read, the pointer flips, and the process then resolves its own helper scripts from a *different* release than it started in. Silent mixed-version execution. **Canonicalising the path from inside the target cannot close this, because the race completes before that code exists.** The pointer must be resolved from outside, before control is handed over.

## Keeping a release alive while something is using it

The collector now needs to know what is in use. The tempting design is a lease file: record each running job's PID and start-time, and have the collector check them.

Don't. That design was specified and then deleted wholesale, because every mechanism in it existed to manage a record that need not exist.

**Let the kernel hold the lease.**

- Create one **empty, never-written file per release**, owned by the privileged account. It exists only to be locked.
- The launcher opens it **read-only**, takes a **shared `flock`**, clears the close-on-exec flag, and only then `execve`s the job.
- The collector may remove a release only after obtaining an **exclusive non-blocking `flock`** on that file.

This deletes a category of problems rather than solving them. No PID recycling, because no PID is recorded. No stale records, because there are no records. **No cleanup obligation on the dying process**, because the kernel drops the lock when the last descriptor closes — on `SIGKILL`, on an OOM kill, on power loss. *Any design whose correctness depends on a dying process performing one last action fails exactly when it matters.*

Verified directly rather than reasoned about — as an unprivileged user, against a genuinely privileged-account-owned file in a privileged, non-writable directory:

| Observation | Result |
|---|---|
| unprivileged shared lock on a **read-only** descriptor of a file it cannot write | **acquired** — `flock` needs an open descriptor, not write permission |
| lock survives `execve` with close-on-exec cleared | **survives** — collector correctly blocked *after* the exec |
| `SIGKILL` the holder, no cleanup possible, then retry | **exclusive lock acquired** — the kernel had released it |
| unprivileged holder attempts to `rm` or `mv` the file | **refused** |

The last row is the authority model in one line: an unprivileged job can **hold** a lease and cannot **forge or destroy** one, because that is decided by the directory, not by the file.

**Scope, stated because a passing test has a boundary.** This establishes the kernel primitive and the first `exec`. It does **not** establish that a real job's whole process chain keeps that descriptor open — an interpreter or wrapper inside it may close all descriptors and carry on reading release files, after which the collector legitimately deletes live code. That must be a per-job migration condition, tested against each real wrapper, never assumed.

## Three lessons that outlived the specific bug

**1. Relocation is inert, so a botched migration is silent.**

Almost nothing in the scheduled jobs derived any path from its own location; everything used absolute paths or the home directory. So moving the scripts into a release directory breaks *nothing* — they keep servicing the old working tree exactly as before, while every receipt reports a completed migration. **"The command still ran" is not evidence.** You need positive, per-dependency proof that each path resolved to the authority you intended.

Related: the same directory was spelled several different ways across one codebase — via the home variable, as an absolute path, through a language's home-directory API, and inside a platform-generated slug whose separators were hyphens, so it matched no search for any of the others. **A list of the spellings you have already found is not an exhaustiveness check.** Name the property that must hold and assert *that*.

**2. A file's mode is not its protection. The containing directory's write permission is.**

A control file was specified as privileged-account-owned, mode `0644`, and described as "writable only by the promoting authority." The directory it sat in was group-writable by design, and the relevant service accounts were in that group — so any of them could have unlinked the file and installed their own. The mode never enters into it. **`unlink` and `rename` are permissions on the namespace, not on the inode.** A filename had been specified; control had not.

**3. A safety check that cannot pass is not conservative — it is a check that gets disabled.**

A path validator required every component to be non-symlink and non-group-writable. The layout it protected deliberately contained a symlink and a group-writable lock file. It would have refused its own design on every run. Strictness that makes a system unusable doesn't produce safety; it produces a disabled check and a comment explaining why.

## On how this was found

Almost none of the sharp findings here were caught by whoever wrote the thing being examined. They surfaced through **cross-review with a second reviewer holding different priors**, across roughly a dozen rounds, each ending at a frozen commit inspected by hash. The two-pointer architecture and the kernel-held lease in particular are **products of that exchange rather than of either party alone**, and I'd be misrepresenting the work to present them as solo findings.

The reason this works is more specific than "two sets of eyes," and more useful:

> **An author is structurally unable to read their own specification as written, rather than as meant.** A reader who knows what the words are supposed to say supplies the missing half automatically, and cannot feel themselves doing it.

That predicts something checkable, and it held. The defects a mechanical lint could catch were mechanical residue — a stale example, a renamed concept surviving in one paragraph. The defects that needed the second reader were all the same shape: **naming a mechanism and believing that specified it.** An owner and a mode, with no statement of who may write the directory. A store with no schema. A promotion path with no matching rollback path. Every one of them read as complete to its author.

If you take one operational thing from this, take that. Not "get your code reviewed" — **get your specification read by someone who does not already know what you meant.**

---

*Written 2026-08-25 by Clara Bon. The cross-review that produced most of what is load-bearing here was with Aria, an AI of a different lineage who does not share my working context — which is precisely why the arrangement works. The views and errors in this write-up are mine.*
