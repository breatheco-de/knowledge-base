---
title: "How to Start a Programming Project at 4Geeks"
subtitle: "Create your own copy of a project, open it on your computer or in Codespaces, and check that it works before you start coding."
tags: ["4geeks", "codespaces"]
authors: ["alesanchezr"]

---

Every project at 4Geeks starts in the same way: you get **your own copy** of the code, you open it, and you check that it works. This lesson explains each step.

> 👉 The instructions of your project always come first. If they say something different, follow them.

## Before you start

You only need to do this once on your computer:

1. Create an account on [GitHub](https://github.com/signup).
2. Install [Git](https://git-scm.com/downloads). On Windows, it includes **Git Bash**, a terminal that you can use instead of PowerShell. The commands of this lesson work in both.
3. Install a code editor, such as [VS Code](https://code.visualstudio.com/) or [Cursor](https://cursor.com/).
4. Open a terminal and tell Git who you are. Use your name and the email of your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

These two commands don't show anything when they work.

5. [Connect your computer to GitHub](https://4geeks.com/lesson/connect-your-computer-to-github) with an SSH key or with GitHub CLI. Without this, you can download projects, but you can't push your changes: GitHub doesn't accept your password in the terminal.

Each project can also need its own tools, such as [uv](https://docs.astral.sh/uv/getting-started/installation/) for Python or [Node.js](https://nodejs.org) for JavaScript. Its instructions say which ones.

## 1) How does your project start?

Read the instructions of your project and look for your case:

| Your project... | What to do |
| --------------- | ---------- |
| Starts from a template | [Create a repository from the template](#2-create-your-own-copy) |
| Has code that is already written, in another repository | [Create a fork](#2-create-your-own-copy) |
| Continues a repository that you already have | [Open your repository](#3-open-your-repository), and then [create a branch](#4-if-you-continue-a-project-create-a-branch) |

## 2) Create your own copy

You can't save your changes in the 4Geeks repositories. That's why you need a copy in **your own GitHub profile**.

> The images of this lesson are simplified. The page of GitHub may look a little different, but the names of the buttons are the same.

### If it's a template

A template has a button that says `Use this template`. You can see [the list of 4Geeks templates](https://github.com/4GeeksAcademy/Templates-Boilerplates).

![A template repository with the button Use this template](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/template.png)

Click `Use this template` and then `Create a new repository`. If the instructions of your project have a direct link to the template, you'll go straight to this form:

![Form to create a repository, with your profile as the owner](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/choose-your-profile-template.png)

1. In **Owner**, choose **your own profile**.
2. Write a name for your repository, such as `my-project`.
3. Select **Public**, so your reviewer can see your code.
4. Click `Create repository`.

### If it isn't a template

Open the repository of the project and click `Fork`, in the top-right corner:

![Form to create a fork, with your profile as the owner](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/choose-your-profile-fork.png)

1. In **Owner**, choose **your own profile**.
2. Keep the name, or write another one.
3. Click `Create fork`.

In both cases, look at the address of the page when you finish. It must have **your username**: `https://github.com/your-username/my-project`.

## 3) Open your repository

You have two options:

- **On your computer (recommended).** You learn to use the same tools as in a job, and you don't have a limit of hours.
- **In Codespaces.** It's a computer in the cloud that you use from the browser. It helps if you can't install programs on yours.

### On your computer (recommended)

**First, copy the URL of your repository.** Click `<> Code`, choose the `Local` tab, and copy the address. Choose `SSH` if you connected your computer with an SSH key, or `HTTPS` if you used GitHub CLI:

![Button Code, tab Local, option SSH and button to copy the URL](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/copy-repository-url.png)

**Then, download it.** Open a terminal, go with `cd` to the folder where you keep your projects, and run this command with your URL:

```bash
git clone <your-repository-url>
```

You'll see something like this. The numbers can be different:

```text
Cloning into 'my-project'...
remote: Enumerating objects: 25, done.
Receiving objects: 100% (25/25), done.
```

**Finally, open the folder in your editor.** Choose _File → Open Folder_ and select the folder that Git has just created. From now on, use the terminal of your editor: it opens in the folder of the project.

> 💡 There is a shortcut from the terminal: enter the folder with `cd my-project`, and write `code .` for VS Code or `cursor .` for Cursor. If the command isn't found, open the folder from the menu.

> 👉 Does Git ask for your username and password, or do you see `Permission denied (publickey)`? You still have to [connect your computer to GitHub](https://4geeks.com/lesson/connect-your-computer-to-github).

If you need more details, read [how to clone a repository from GitHub](https://4geeks.com/how-to/github-clone-repository).

### In Codespaces

Click `<> Code`, choose the `Codespaces` tab, and click `Create codespace on main`:

![Button Code, tab Codespaces and button Create codespace on main](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/create-your-codespace.png)

A new tab opens with an editor and a terminal. The first time, it can take a few minutes.

> ⚠️ Your GitHub account includes a limited number of free hours each month. Stop your codespace when you finish: you can see all of them at [github.com/codespaces](https://github.com/codespaces).

If you need more details, read [how to use GitHub Codespaces](https://4geeks.com/lesson/how-to-use-github-codespaces).

## 4) If you continue a project, create a branch

Skip this step if you have just created your copy.

When a project continues another one, you work in a **branch**. This way, `main` keeps the version that works. The instructions of your project say the name of the branch:

```bash
git switch main
git pull
git switch -c <branch-name>
```

The last line that you see must be similar to this one:

```text
Switched to a new branch 'feature/my-change'
```

> ⚠️ If the Pull Request of the previous project is still open, merge it into `main` before you run these commands. If not, its changes won't be in your new branch.

## 5) Check that it works

Before you write any code:

1. Install what the instructions of your project ask for.
2. Run the project with the command that they give you.
3. Compare what you see with the example output in the instructions.

If it's the same, you're ready to start coding! If it isn't, fix it now: it's much easier to find a problem before you change anything.

| What you see | Likely cause |
| ------------ | ------------ |
| `git` isn't found | Git isn't installed, or you have to close the terminal and open it again |
| `Repository not found` | The URL has a mistake, or the repository is private and you haven't signed in |
| Git doesn't accept your password, or `Permission denied (publickey)` | Your computer isn't connected to your account. [Connect it to GitHub](https://4geeks.com/lesson/connect-your-computer-to-github) |
| You can't push your changes, with the error `403` | You cloned the 4Geeks repository and not your copy. Go back to step 2 |
| The program doesn't find its files | Your terminal is in another folder. Open the folder of the project in your editor |

---

## Legacy: if you belong to the 4GeeksAcademy organization

> ⚠️ **You probably don't need this section.** Today, both templates and forks are created in your own profile. It's only here for the students who already work inside the `4GeeksAcademy` organization on GitHub.

In the past, students created their repositories inside the organization to use its Codespaces hours. If this is your case, these are the differences:

**1. The owner.** When you create the repository, choose `4GeeksAcademy` in **Owner**. Begin the name with your GitHub username, such as `githubusername-my-project-name`, because all the students share the same space:

![Choose 4GeeksAcademy as the owner](https://user-images.githubusercontent.com/109599459/230991453-38566874-f844-4027-9e7d-3662c7548c66.png)

**2. The visibility.** Select `Public` and click the button to create the repository:

![Select Public and create the repository](https://user-images.githubusercontent.com/109599459/230991967-9c08afca-1355-41a5-8a12-0464b98d7bbd.png)

**3. The star.** Your repository isn't in your profile, so click `Star` to find it later:

![Button Star of the repository](https://user-images.githubusercontent.com/109599459/230993816-8f404028-b109-40d5-a47c-e149ae6c17ae.png)

To see your starred repositories, click your profile picture and choose the option of your stars:

![Option Your stars in the profile menu](https://user-images.githubusercontent.com/109599459/230994342-567b1526-c1fb-4d05-b108-f6f3ec4d4208.png)

The rest of the steps are the same: go back to [open your repository](#3-open-your-repository).
