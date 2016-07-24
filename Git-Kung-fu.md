### Compress multiple feature commits and push them to the develop branch:
```
   1. git rebase -i origin/develop;    // Compress commits and write commit message describing your changes
   2. git checkout develop;            // Switch to develop branch
   3. git fetch;                       // Fetch any changes that are not on your local working copy
   4. git pull;                        // Get your local develop branch up-to-date
   5. git merge feature-[featurename]; // Merge feature branch into develop branch
   6. git push origin develop;         // Push changes
```