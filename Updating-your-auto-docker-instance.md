How to incorporate changes to auto-docker that occurred since initializing your repository.
You will want to do this if there are new enhancements or bug fixes that you want to incorporate.
This process can be difficult, especially if conflicts have arisen, and is recommended only for advanced git users.

It is recommended to do auto-docker upgrades via a pull request to help you view the proposed changes and to ensure the build uses the updates.

1. Checkout a new branch to use as the pull request head branch:

``` sh
# This command names the branch using the current date, i.e. auto-docker-2020-11-06
git checkout -b auto-docker-$(date '+%Y-%m-%d')
```

2. Pull the new commits from auto-docker, but do not automerge:

``` sh
# if rootstock remote is not set, add it
git config remote.auto-docker.url || git remote add auto-docker https://github.com/utsw-bicf/auto-docker.git

git pull --no-ff --no-commit --allow-unrelated-histories auto-docker <latest_tag> 
```

If all goes well, there won't be any conflicts.
However, if there are conflicts, follow the suggested commands to resolve them.

You can add the changes incrementally using `git add --patch`.
This is helpful to see each upstream change.
You may notice changes that affect how items in `content` are processed.
If so, you should edit and stage `content` files as needed.
When there are no longer any unstaged changes, then do `git commit`.

There might be some manual updates needed to please visit  [Changes and user-specific changes](https://github.com/utsw-bicf/auto-docker/wiki/Changes-and-user-specific-changes) page.

If updating `main` via a pull request, proceed to push the commit to GitHub and open a pull request.

Once the pull request is ready to merge, use GitHub's "Create a merge commit" option rather than "Squash and merge" or "Rebase and merge" to preserve the auto-docker commit hashes.