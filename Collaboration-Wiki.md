To ensure that collaboration via git works fine with our team we agreed on the following rules:

1. Keep commits locally for as long as is possible.

2. Keep commits in logical but small units. This makes rebasing (to merge) feature branches that were based on older commits of the master branch easier.

3. Compress them into logical commit blocks when pushing to master (F.e. if you have "Work in Progress" commits for a feature, squash them all into the commit that actually adds said feature).
You can do so by using git's rebase feature:
   ```
   git rebase -i origin/master;
```



4. Make a separate branch if experimental code has to be shared/looked at by others/needs to be uploaded for a meeting:
   ```
   while (changes were made on local master) {
       // Note: use git add -A if you want to stage all files
       git add <File_that_needs_to_be_committed>;
   }
   git checkout -b <name_of_your_experimental_branch>;
   git status;
   if (staged files exist) {
      git commit;
   }

   // Do this last step only if you want to upload your experimental branch
   git push -u origin <name_of_your_experimental_branch>;
```

5. If we decide to merge an experimental change with the master branch, the following procedure should avoid mess:
    
   ```
   git fetch;
   git checkout <name_of_your_experimental_branch>;

   /* Clean up commits (see step 2. for details). As a cool side effect this 
    * prevents the "merge" commits that git would create if we merged without
    * rebasing first.
    */
   git rebase -i origin/master;
   git checkout master;
   if (changes on origin/master exist) {
      git pull;
   }
   git merge <name_of_your_experimental_branch>;
```