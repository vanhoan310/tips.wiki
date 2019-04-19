1. To list remote branches:
`git branch -r`

2. You can check them out as local branches with:
`git checkout -b LocalName origin/remotebranchname`

3. Download a local branch and make a new branch from that <br>
`git checkout -b newlocalbranchname origin/branch-name`

4. Git pull <br>
- In the simplest terms, git pull does a git fetch followed by a git merge.
- You can do a git fetch at any time to update your remote-tracking branches under refs/remotes/<remote>/.
- This operation never changes any of your own local branches under refs/heads, and is safe to do without changing your working copy. I have even heard of people running git fetch periodically in a cron job in the background (although I wouldn't recommend doing this).
A git pull is what you would do to bring a local branch up-to-date with its remote version, while also updating your other remote-tracking branches.

5. Create and manage branches <br>
https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches

6. Install git on local machine 
http://joemaller.com/908/how-to-install-git-on-a-shared-host/

7. Git pull/push: git pull https://github.com/vanhoan310/scRNAseq_clustering_benchmark <br>
git push https://github.com/vanhoan310/scRNAseq_clustering_benchmark.git

8. Remove large files <br>
`$ git rm --cached giant_file` <br>
`# Stage our giant file for removal, but leave it on disk` <br>
`git commit --amend -CHEAD` <br>
`# Amend the previous commit with your change`<br>
`# Simply making a new commit won't work, as you need`<br>
`# to remove the file from the unpushed history as well`<br>
`git push`<br>
`# Push our rewritten, smaller commit`<br>