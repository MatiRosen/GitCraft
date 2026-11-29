# Pull request screenshots

This branch holds public visual evidence for GitCraft pull requests. Keep screenshots, short screen recordings, and this README here. App source belongs on the corresponding feature or fix branch.

## Add screenshots

1. Capture GitCraft using a disposable repository and sample data. Review the visible window for credentials, personal information, private repository names, and unrelated windows before uploading.
2. Put assets in the pull request's numbered folder with descriptive names, such as `120/before.png` and `120/after.png`. Use a new filename for a revised capture so previous evidence remains available.
3. Append a commit to `pr-screenshots` and push it. If another upload landed first, fetch the branch and rebase the new commit before pushing.
4. In the PR's **Visual evidence** section, embed each capture with alt text and a URL pinned to the asset commit. The review will continue to show the same image when the branch advances.

```markdown
![Commit messages after the graph layout fix](https://raw.githubusercontent.com/MystifiedSky/GitCraft/2cfcc1c0c28653c0b735a3d486f8a9c3f6ebc345/120/after.png)
```

Contributors without write access can attach images directly in GitHub's pull request editor or embed images from their own public fork. Maintainers can use this branch when they want a shared home for the evidence.

The [screenshot ruleset](https://github.com/MystifiedSky/GitCraft/rules/28323877) blocks deletion and force-pushes. Normal fast-forward uploads are allowed.
