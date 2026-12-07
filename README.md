# Employee Management — Git Collaboration Practice

A small HTML/CSS starter project for practicing Git and GitHub workflows:
**fetch, pull, merge, branches, and Pull Requests**.

## Files in the starter version

- `index.html` — home page
- `login.html` — login form layout
- `style.css` — shared styling

`registration.html` is intentionally not included. Add it as your feature-branch task.

## 1. Create a GitHub repository

Create an empty repository named `employee-management-git-practice` on GitHub.
Do not initialize it with a README because this ZIP already contains one.

## 2. First developer: publish the starter project

Open this folder in VS Code, then run:

```bash
git init
git add .
git commit -m "Initial employee management project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/employee-management-git-practice.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## 3. Developer A: create a feature branch

```bash
git switch -c feature-registration
```

Create `registration.html` with a name, email, password and Register button.
Link it to `style.css`. Then run:

```bash
git add registration.html
git commit -m "Add employee registration page"
git push -u origin feature-registration
```

## 4. Developer B: practice fetch

Clone the repository into a separate folder (or use another computer):

```bash
git clone https://github.com/YOUR-USERNAME/employee-management-git-practice.git
cd employee-management-git-practice
git fetch origin
git branch -r
```

You should see `origin/feature-registration` after Developer A pushes it.
Fetch downloads remote branch information and commits, but does not merge them into your current branch.

## 5. Practice merge locally

On Developer B's clone:

```bash
git switch -c merge-demo main
git merge origin/feature-registration
```

Inspect the files and confirm `registration.html` is present. This merges the fetched feature branch into `merge-demo`, not `main`.

## 6. Practice a GitHub Pull Request

On GitHub, open **Pull requests → New pull request**.

- Base: `main`
- Compare: `feature-registration`

Create the Pull Request, review the changed files, and merge it when ready.

A Pull Request is a GitHub review-and-merge request; it is not a Git command.

## 7. Developer B: practice pull

After the Pull Request is merged, update Developer B's local `main`:

```bash
git switch main
git pull origin main
```

Check that `registration.html` is now present.

## Quick difference

- `git fetch origin` — download remote updates; do not merge into the current branch.
- `git pull origin main` — fetch and integrate the remote `main` branch into the current branch.
- `git merge <branch>` — integrate another branch into the current branch.
- Pull Request — ask teammates to review and merge a branch on GitHub.

## Note

This is a front-end learning project only. The login and registration forms are visual examples; they do not authenticate users or save data because there is no backend or database.
