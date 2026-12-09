
# Fork the Project and Set Up Your Local Repository

Before you start working on the project, let's get Git and GitHub ready on your system. If you're new to Git, don't worry! Just follow these steps one by one.

The basic idea is to create your own copy of the original repository, work on it from your laptop, and push your changes to your GitHub account. You'll also learn how to get updates whenever the original repository changes.

## 1. Install Git (One-time setup)

If you haven't installed Git yet, download it from:

https://git-scm.com/downloads

Once installed, open your terminal and check whether Git is working:=


```bash
git --version
```

If it displays a version number, Git is ready to use!

## 2. Configure Git (One-time setup)

Git needs to know your name and email whenever you make a commit.

Run the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the email associated with your GitHub account, if possible.

You only need to do this once on your computer.

## 3. Fork the Project (One-time setup)

1. Open the original GitHub repository shared with you.
2. Click on the **Fork** button in the top-right corner.
3. Select your GitHub account if prompted.

This creates your own copy of the original repository under your GitHub account. You'll be working with this copy throughout the project.

## 4. Clone Your Fork (One-time setup)

Now, open the fork you just created on GitHub.

1. Click the green **Code** button.
2. Copy the HTTPS URL.
3. Open your terminal and run:

```bash
git clone https://github.com/YOUR-USERNAME/REPOSITORY.git
```

Replace the URL with the one you copied from your fork.

Move into the project folder:

```bash
cd REPOSITORY
```

If you're using VS Code, open the project with:

```bash
code .
```

You now have a local copy of your repository on your laptop!

## 5. Connect to the Original Repository (One-time setup)

There are two remote connections you should know about:

- **origin:** Your fork on GitHub. Git automatically sets this up when you clone your fork. You'll push your changes here.
- **upstream:** The original repository. This connection isn't added automatically, so you'll need to set it up manually. You'll use it to get updates from the original repository.

To add the original repository as `upstream`, run:

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/REPOSITORY.git
```

Replace the URL with the HTTPS URL of the original repository.

To check whether both remotes are configured correctly, run:

```bash
git remote -v
```

You should see both `origin` and `upstream` listed.

That's it! You won't need to repeat this setup for the same repository.

## 6. Save Your Changes (Whenever you make changes)

Now you can start working on the project!

Whenever you make changes and want to save them, follow these steps.

**Step 1: Check what has changed**

```bash
git status
```

This shows the files you've modified or added.

**Step 2: Stage your changes**

```bash
git add .
```

This prepares your changes for the next commit.

**Step 3: Commit your changes**

```bash
git commit -m "Add perceptron implementation"
```

A commit is like a checkpoint that saves your work. Try to use a short message that describes what you've done.

## 7. Push Your Changes to GitHub (Whenever you make a new commit)

Your changes are now saved locally. To upload them to your fork on GitHub, run:

```bash
git push origin main
```

This updates your GitHub fork with your latest commits.

Remember, `origin` points to your fork, so your changes will be uploaded to your own repository.

## 8. Get Updates from the Original Repository (Whenever there are new updates)

As the project progresses, the original repository may receive new files, instructions, or improvements.

To get these updates into your own repository, first make sure your local changes are committed.

**Step 1: Fetch the latest updates**

```bash
git fetch upstream
```

This downloads the latest changes from the original repository without modifying your local files.

**Step 2: Merge the updates into your local main branch**

```bash
git merge upstream/main
```

This brings the latest changes from the original repository into your local project.

**Step 3: Push the updates to your fork**

```bash
git push origin main
```

Now your local repository and your GitHub fork are both up to date!

If Git reports a merge conflict, don't panic. It simply means Git needs your help combining changes made to the same part of a file.

---

## Quick Reference

| Task | Command |
|---|---|
| Check changes | `git status` |
| Stage changes | `git add .` |
| Commit changes | `git commit -m "message"` |
| Push changes to your fork | `git push origin main` |
| Fetch original repository updates | `git fetch upstream` |
| Merge original updates locally | `git merge upstream/main` |

## A Few Things to Remember

- Git installation and identity configuration are one-time steps per computer.
- Forking, cloning, and adding the `upstream` remote are one-time steps for this repository.
- Whenever you make new changes, use `git add`, `git commit`, and `git push`.
- Whenever the original repository gets updated, fetch and merge those changes, then push them to your fork.
- We'll be working directly on the `main` branch throughout the project.

**You're all set!** Once the initial setup is done, working with Git becomes much easier. Happy coding!
