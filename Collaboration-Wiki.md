To ensure that collaboration via git works fine with our team we agreed on the following rules:

Use this branching model: http://nvie.com/posts/a-successful-git-branching-model/

In short:

1. To create a new feature, create a feature-[featurename] branch where you can experiment with the new feature. In a feature branch you should only experiment with one specific feature. Do NOT mix and match. Try to keep commits in the feature branch logical and small. Also try to keep the feature branch local to your own machine but don't feel to bad about pushing it to GitHub to show off your work (just delete it when it's no longer needed as described in step 3).

2. Once a feature is finished, compress the commits into a single feature commit and merge into the develop branch.

   ```
   1. git rebase -i origin/develop;    // Compress commits and write commit message describing your changes
   2. git checkout develop;            // Switch to develop branch
   3. git fetch;                       // Fetch any changes that are not on your local working copy
   4. git pull;                        // Get your local develop branch up-to-date
   5. git merge feature-[featurename]; // Merge feature branch into develop branch
   6. git push origin develop;         // Push changes
```

3. Delete the old feature-branch both locally and (if ever pushed) on GitHub.

   ```
    1.  git branch -d feature-[featurename];            // Delete local branch
   (2.) git push origin --delete feature-[featurename]; // Delete remote branch on github
```

4. To release a new version, merge (using fast-forward) into the master branch and tag the version. Might be a good idea to cryptographically sign this tag.