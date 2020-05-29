## Checking differences

To check differences you can use the following set of commands. You can replace the [commit] placeholders with the SHA of the commit, with the name of a branch, or with a reference to the current position (HEAD, HEAD~1, etc). The order in which you provide the commits determines who uses '---' and '+++' (plus something else in the last command), so I advise to think of the first commit as the base and the second commit as the modifications.

```
# Two points show difference in all files between two commits
git diff [commit_a]..[commit_b]

# Better to add option to see only files changed
git diff --name-only [commit_a]..[commit_b]

# And then you can check each file
git diff [commit_a]..[commit_b] -- main.c

# Finally, if you need to be super-specific
git diff [commit_a]:[path/to/file_a] [commit_b]:[path/to/file_b]

# Difference between commit_b and common ancestor of both (order here matters the most)
git diff [commit_a]...[commit_b]

```

## Getting a file from a different commit

You first load (checkout) the commit/branch where you want to work, and once there you load (checkout) just the single file you need from your source commit/branch.

```
git checkout [commit_target]
git checkout [commit_source] -- [file_name]
```