git status                      # README.md dans la copie de travail (Untracked ou modified)
git add README.md
git status                      # "Changes to be committed" → il est dans l'index
git commit -m "Add README with project description"
git status                      # "Your branch is ahead of 'origin/master' by 1 commit"
git log
