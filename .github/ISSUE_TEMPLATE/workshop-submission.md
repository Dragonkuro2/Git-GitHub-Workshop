---
name: Workshop Submission
about: Track each exercise step and submit your answers
title: "[Full Name] - Git Workshop"
labels: ''
assignees: ''

---

**Full Name:** 
**GitHub Profile URL:** 

---

### Exercise 0: One-Time Setup
- [ ] Verified Git installation (`git --version`)
- [ ] Configured `user.name` and `user.email`
- **Q0:** Paste your `git --version` output: ` `

---

### Exercise 1: Clone a Repo (Remote to Local)
- [ ] Created `git-clone-practice` on GitHub with a `README.md`
- [ ] Cloned the repo locally (`git clone`)
- [ ] Edited `README.md` and checked `git status`
- [ ] Staged (`git add`), committed (`git commit`), and pushed (`git push`)
- **Repo Link:** 
- **Q1:** What status did Git show for `README.md` after editing it, before `git add`?
  > Answer: 

---

### Exercise 2: Push a Local Project (Local to Remote)
- [ ] Created `git-local-project` and ran `git init`
- [ ] Created `index.txt`, staged, and made the initial commit
- [ ] Edited `index.txt`, checked `git diff`, and made a 2nd commit
- [ ] Linked to an empty GitHub repo (`git remote add origin`) and pushed
- **Repo Link:** 
- **Q2:** Paste the output of `git log --oneline`:
```text

```

---

### Exercise 3: Branching & Merging
- [ ] Created and switched to branch `feature-notes`
- [ ] Created and committed `notes.txt` on `feature-notes`
- [ ] Switched back to `main` and checked the folder
- [ ] Merged `feature-notes` into `main`, deleted the branch, and pushed
- **Q3:** What happened to `notes.txt` in your folder when you switched back to `main` before merging?
  > Answer: 

---

### Exercise 4: Pulling Remote Changes
- [ ] Edited `README.md` directly on GitHub and committed
- [ ] Ran `git pull` locally and confirmed the new line appeared

---

### Exercise 5: Resolving a Merge Conflict
- [ ] Edited line 1 of `README.md` on GitHub and locally (without pulling)
- [ ] Ran `git pull` and triggered the merge conflict
- [ ] Removed conflict markers, kept the final text, committed, and pushed
- **Q5:** Link to your conflict-resolution commit on GitHub: 

---

### Exercise 6: Pull Requests
- [ ] Created branch `update-readme`, committed a change, and pushed the branch
- [ ] Opened a Pull Request on GitHub and inspected the **Files changed** tab
- [ ] Merged the Pull Request and synced local `main` with `git pull`
- **PR Link:** 

---

### Final Command Log
Paste the output of `history | grep git`:
```text

```
