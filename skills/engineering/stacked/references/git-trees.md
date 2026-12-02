# Capturing and comparing Git trees

Keep three revisions distinct. The **preimage** is the tree the selected change was made against. The **source** is that tree with the selected change applied. The **target** is the pinned commit the bottom PR will target. They can differ when a PR is behind its base or a patch was written on another branch.

## Capture an uncommitted or supplied diff

1. Work from the source repository root. Choose a private temporary directory and an index path inside it that does not yet exist. Set `GIT_INDEX_FILE` to that absolute path for scratch-index commands only. Initialize it with `git read-tree <starting-revision>`. Read staged and unstaged diffs from the original index with that override unset.
2. Choose the matching input below. For a partial file, apply only the approved hunks with `git apply --cached --check` followed by `git apply --cached` against the scratch index. Generate patches with `git diff --binary --full-index --no-ext-diff --no-textconv --ignore-submodules=none`. Preserve their whitespace when applying, including when local configuration would fix it (`--whitespace=nowarn`).

   | Input | Starting revision and contents |
   | --- | --- |
   | Whole working diff | Seed from `HEAD`. For each fully selected file, use `git --literal-pathspecs add -A -- <file>` against the scratch index to capture its final contents or deletion. Include approved untracked files by exact name. |
   | Staged edits only | For the full staged diff, use `git write-tree` on a copy of the original index. For a subset, seed from `HEAD` and apply the scoped cached diff from the original index. Both preserve the staged version of a file with later edits. |
   | Unstaged edits only | Use the original index tree as the preimage. Obtain its tree ID with `git write-tree` on a copy of the index, seed the scratch index with that ID, then apply the scoped working diff from the original index. Include selected untracked files explicitly. |
   | Branch plus working edits | In the checkout at the named tip, seed from that tip and capture the selected working edits as above. Use the branch's merge base as the preimage of the combined change. |
   | Supplied patch | Seed from its identified preimage. Run `git apply --cached --check <patch>`, then `git apply --cached <patch>`. Request a complete patch or its source when the supplied text cannot reproduce a binary or missing hunk. |

3. Inspect the resulting tree against the preimage. After plan approval, use its `git write-tree` result to create the snapshot with `git commit-tree <tree> -p <source-commit> -m "Snapshot for stacked PRs"`. Create the approved backup with `git branch <backup> <snapshot-commit>` in the user's local repository. For committed branch or PR input, the pinned head already serves as the snapshot.

## Compute the expected tree

If the preimage and target have identical trees, the source tree is the expected result. Otherwise replay the entire approved delta onto the target in one operation. Set `PREIMAGE`, `TARGET`, and `SOURCE` to the recorded Git object IDs for this comparison.

```sh
git merge-tree --write-tree --merge-base="$PREIMAGE" "$TARGET" "$SOURCE"
```

Accept the emitted tree ID only on exit status zero. On older Git, seed a scratch index from the target, apply the full binary-capable preimage-to-source patch with `git apply --cached --3way`, and write the tree after a clean application. Inspect conflicts before proceeding. Record the expected ID before assembling the layers. [Git merge-tree manual](https://git-scm.com/docs/git-merge-tree)

## Verify several stacks together

In a disposable clone containing the verified layer commits, detach at the pinned target. Merge each terminal tip once with `git merge --no-ff --no-edit <tip>`, including tips for independent chores. Git ancestry brings in the lower layers and any shared preparation. Keep these verification merges local. A conflict between supposedly independent tips calls for reviewing their hunk ownership or dependency order.

Compare `git rev-parse 'HEAD^{tree}'` in the verification checkout with the expected ID. Equality covers paths, blobs, executable bits, symlinks, and submodule commit IDs. If the IDs differ, use `git diff --raw <expected-tree> <actual-tree>` and inspect the differing paths. Resume publication only after the trees match.
