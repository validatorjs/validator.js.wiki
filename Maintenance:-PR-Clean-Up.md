# Guide for Cleaning up a PR

We have situation where someone opens a PR and they are not able to do some clean-ups before it's landed.

**Steps:**

- Make sure your local `master` is up to date with the `origin/master`, `origin` being `validatorjs/validator.js`
- Create a `remote` pointing to the repo where the PR originated from, e.g. for the case of [PR#923](https://github.com/validatorjs/validator.js/pull/923):
  ```
  $ git remote add other git@github.com:odrzutowiec/validator.js.git
  ```
  ![update-pr-1](https://user-images.githubusercontent.com/261265/60383359-33f5a380-9a78-11e9-821f-91ef1bd2866b.png)
- Checkout a new branch off `master`, can name it `chore-clean-#<pr-id>`
- Fetch the work from the remote branch (will not always be `master`, depends on what the author called it), e.g.
  ```
   $ git fetch other master
  ```
- Merge the fetched branch and fix merge conflicts if any (NB: using [`-X theirs`](https://stackoverflow.com/questions/173919/is-there-a-theirs-version-of-git-merge-s-ours), then fix the issues on rebuid (`npm test`), e.g.
  ```
  $ git merge other/master
  ```
- **Make all the necessary changes**, run tests and commit the work.
- In your **commit body**, remember to add:
  ```
  Co-authored-by: name <name@example.com>
  
  closes #<pr-id> #<original-issue-id-if-any>
  ```
- Push the new work to _your remote_ (the fork on your GH profile), eg.
  ```
  $ git push prof chore-clean-#923
  ```
- Go to GH and create a new PR, linking it up with the old PR.