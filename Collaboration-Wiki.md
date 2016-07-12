To ensure that collaboration via git works fine with our team we agreed on the following rules:

1. Keep commits locally for as long as is possible.

2. Compress them into logical commit blocks when pushing to master (F.e. if you have "Work in Progress" commits for a feature, squash them all into the commit that actually adds said feature).
You can do so by using git's rebase feature:
    ```git rebase -i origin/master;```

3. Make a separate branch if experimental code has to be shared/looked at by others/needs to be uploaded for a meeting:
    ```while (changes were made to files and they need to be committed on a different branch) {
        git add <File_that_needs_to_be_committed>;  // Note: use git add -A if you want to stage all files
    }
    git checkout -b <name_of_your_experimental_branch>;
    git status;
    if (staged_files_exist) {
        git commit;
    }

    // Do this last step only if you want to upload your experimental branch
    git push -u origin <name_of_your_experimental_branch>;```

4. If we decide to merge an experimental change with the master branch, the following procedure should avoid mess:
    ```git fetch;
    git checkout <name_of_your_experimental_branch>;
    git rebase -i origin/master; // Clean up commits in this step as well, see step 2. for details
    git checkout master;
    if (changes on origin/master exist) {
        git pull;
    }
    git merge <name_of_your_experimental_branch>;```
