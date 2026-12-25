# Week 2: Git and GitHub branch exercise

Use these steps in Git Bash or the VS Code terminal from the repository folder. If the repository was cloned from GitHub, skip `git init` and the first `git add`/commit if it already has commits.

```sh
git init
git add .
git commit -m "Build internship cloud portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/internship-cloud-portfolio.git
git push -u origin main
```

Make and merge a small feature branch:

```sh
git switch -c docs/learning-notes
# Edit this README or docs/git-workflow.md with a short note about what you learned.
git add README.md docs/git-workflow.md
git commit -m "Add learning notes"
git push -u origin docs/learning-notes
git switch main
git merge docs/learning-notes
git push
```

If the GitHub repository was initialized with a README separately, clone that repository first and copy the project files into the clone, or reconcile the histories before pushing. Never commit passwords, AWS access keys, `.env` files, or private documents.

The branch exercise is documented here so each command and the merge can be repeated during the Week 2 module.


## Branch exercise checkpoint

This documentation change was submitted from `docs/git-branch-practice` and merged into `main` through a pull request, demonstrating a feature-branch workflow.
