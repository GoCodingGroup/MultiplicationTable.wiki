### Compress multiple feature commits and push them to the develop branch:
```
   1. git rebase -i origin/develop;
   2. git checkout develop;
   3. git fetch;
   4. git pull;
   5. git merge feature-[featurename];
   6. git push origin develop;