Reviewing open-source pull requests is simple using [gh pr checkout](https://cli.github.com/manual/gh_pr_checkout). 

## gh pr checkout
You can check out any pull request, including from forks, in a repository using its pull request number.

###
You must first [install the gh cli](https://github.com/cli/cli#installation). For mac users with homebrew, you can run `brew install gh`.

### Check out a pull request in git:

```gh pr checkout {<number> | <url> | <branch>} [flags]```

For example:
```gh pr checkout 937```

You can reference the pull request number in the title, it will be the number following the hash `#937`. 