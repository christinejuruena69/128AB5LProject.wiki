#Workflow and Github Conventions
### Rules!
  * **NEVER** push to master. Your TL will do that for you.
  * Your TL will *not* review your code if you do not do a pull request

### Steps
  1. Create a new branch with a sensible name. They should be self documenting
    ```
        git branch Teacher/navbar
    ```
  2. Work on that branch. Create more local branches if you wish. Commit only when working, use git stash if it is not.
  3. Before you push online, make sure you have followed our [javascript](https://github.com/christinejuruena69/128AB5LProject/wiki/Javascript-Conventions) and [HTML/CSS](https://github.com/christinejuruena69/128AB5LProject/wiki/HTML-and-CSS-Conventions) conventions
  4. If your code is working, merge the remote master TO YOUR BRANCH

    ```
        git pull origin master
    ```
  5. Resolve merge conflicts if necessary. Repeat step 3 and 4 if it takes you a long time to do it.
  6. Push to remote with the same branch name as you have in the local machine

    ```
        git push origin Teacher/navbar
    ```
  7. Go to [our online Repo](https://github.com/christinejuruena69/128AB5LProject) and make a pull request. 
  8. **Go to master** and create a branch from there for your next module.

    ```
        git checkout master
        git checkout -b Admin/AddStudent

    ```
  9. Work on your next module
  10. Frequently check your Pull Request if your TL has comments on your code, or (s)he has merged it.
  11. If you run into trouble, and Google cannot seem to fix it, ask your TL for help. **IF YOU HAVE ISSUES, TELL THEM ASAP SO YOU DO NOT HALT THE ENTIRE CLASS'S PROGRESS** 


### Commit messages
  * Commit messages should be in **present** tense. **Never commit with garbage/joke messages.**
  * Commit messages should document any additional features found in that commit.

```
// GOOD
  "Add login buttons to navbar"
// BAD
  "FINAL COMMIT NA PLSSSSS"
  "Fixed bug"
  "something"
```

