---
title: "Connect Your Computer to GitHub"
subtitle: "Set up an SSH key, or use GitHub CLI, so you can clone, pull and push your projects without problems."
tags: ["4geeks", "git", "github"]
authors: ["ehiber"]

---

GitHub needs to know who you are before it accepts your changes. **Your GitHub password doesn't work for this**: GitHub stopped accepting it for Git in 2021. That's why `git push` can fail even if you write the right password.

In this lesson you connect your computer once, and then `git clone`, `git pull` and `git push` work in all your projects.

> 👉 Do you work in GitHub Codespaces? You don't need this lesson: it's already connected to your account.

## Choose one way

| Way | Choose it if... | The URL of your repositories |
| --- | --------------- | ---------------------------- |
| [SSH key](#option-1-ssh-key-recommended) (recommended) | You want the way that works the same on Windows, macOS and Linux. You'll also use SSH keys to connect to servers | `git@github.com:your-username/my-project.git` |
| [GitHub CLI](#option-2-github-cli) | You prefer to sign in from the browser, and you can install one more program | `https://github.com/your-username/my-project.git` |

You only need one of the two. On Windows, Git can also open the browser by itself the first time that you use an HTTPS URL. If that works for you, you're already connected.

## Option 1: SSH key (recommended)

An SSH key is a pair of files. They work like a lock and its key:

- **The public key** (`id_ed25519.pub`) is the lock. You give it to GitHub.
- **The private key** (`id_ed25519`) is the key that opens it. It never leaves your computer.

> ⚠️ **Never share the private key.** Don't send it, don't paste it in a chat, and don't add it to a repository. The one that you copy always ends in `.pub`.

The commands are the same in Git Bash, PowerShell, macOS and Linux.

### 1. Check if you already have a key

```bash
ls ~/.ssh/*.pub
```

- If you see `id_ed25519.pub`, you already have a key. **Go to step 3**, so you don't replace it.
- If you see an error that says that the file or the path doesn't exist, you don't have any. Continue with step 2.

### 2. Create the key

Use the email of your GitHub account:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

It asks you three things:

1. **Where to save it.** Press `Enter` to accept the place that it proposes.
2. **A passphrase.** It's a password for the key, and it protects you if somebody uses your computer. While you write it, you don't see anything on the screen: that's normal. You can also press `Enter` to leave it empty, but it's less safe.
3. **The same passphrase again.**

At the end, you'll see something like this:

```text
Your identification has been saved in /home/you/.ssh/id_ed25519
Your public key has been saved in /home/you/.ssh/id_ed25519.pub
```

> ⚠️ If it asks `Overwrite (y/n)?`, write `n`. You already have a key, and replacing it would break what you use it for.

### 3. Add the public key to GitHub

Show the **public** key:

```bash
cat ~/.ssh/id_ed25519.pub
```

It's only one line. Copy it complete, from `ssh-ed25519` to your email:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... you@example.com
```

Then open [github.com/settings/ssh/new](https://github.com/settings/ssh/new). You can also get there from your profile picture, in _Settings → SSH and GPG keys → New SSH key_:

![Form to add an SSH key in GitHub](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/add-ssh-key.png)

1. In **Title**, write a name for your computer, such as `My laptop`.
2. Leave **Key type** in `Authentication Key`.
3. Paste the line in **Key**.
4. Click `Add SSH key`. GitHub may ask you to confirm that it's you.

> The image is simplified. The page of GitHub may look a little different.

### 4. Test the connection

```bash
ssh -T git@github.com
```

The first time, it asks if you trust GitHub:

```text
The authenticity of host 'github.com' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Compare the fingerprint with [the ones that GitHub publishes](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). If it's the same, write `yes`. If your key has a passphrase, write it too. You're connected when you see your username:

```text
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

It looks like an error, but it isn't. It only means that GitHub knows who you are.

### 5. Use the SSH URL

**For a new project**, click `<> Code`, and choose `Local` and then `SSH`. The URL begins with `git@github.com`:

```bash
git clone git@github.com:your-username/my-project.git
```

**For a project that you already cloned with HTTPS**, you don't have to clone it again. Change its URL from the folder of the project:

```bash
git remote set-url origin git@github.com:your-username/my-project.git
git remote -v
```

The second command shows the new URL two times:

```text
origin  git@github.com:your-username/my-project.git (fetch)
origin  git@github.com:your-username/my-project.git (push)
```

> 💡 If you have to write your passphrase too many times, read [how to save it in your computer](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/working-with-ssh-key-passphrases).

## Option 2: GitHub CLI

GitHub CLI is a program called `gh`. You only use it to sign in: after that, you keep using the normal commands of Git, such as `git push`.

1. [Install GitHub CLI](https://cli.github.com/), close the terminal and open it again.
2. Sign in:

```bash
gh auth login
```

3. Answer its questions. Move with the arrow keys and press `Enter`:

| Question | Your answer |
| -------- | ----------- |
| Where do you use GitHub? | `GitHub.com` |
| What is your preferred protocol for Git operations? | `HTTPS` |
| Authenticate Git with your GitHub credentials? | `Yes`. **This is the important one**: without it, `gh` works but `git push` doesn't |
| How would you like to authenticate? | `Login with a web browser` |

4. Copy the code that appears, and paste it in the page that opens in the browser.
5. Check that it worked:

```bash
gh auth status
```

```text
✓ Logged in to github.com account your-username
```

Did you sign in some time ago, and `git push` still doesn't work? Run this command. It doesn't show anything when it works:

```bash
gh auth setup-git
```

Now clone your repositories with the URL that begins with `https://`.

## Common problems

| What you see | What it means | What to do |
| ------------ | ------------- | ---------- |
| `Password authentication is not supported for Git operations` | You wrote your GitHub password | Follow one of the two options of this lesson |
| `Permission denied (publickey)` | GitHub doesn't recognize your key | Check that you added the `.pub` file of **this** computer to **your** account |
| `Permission to ... denied to ...`, with the error `403` | You're signed in, but that account can't write in the repository | Look at the username in the message. If it isn't yours, delete the saved GitHub account: on Windows, in the _Credential Manager_; on macOS, in _Keychain Access_. If it's yours, you cloned a repository that isn't your copy |
| `Repository not found` | The URL has a mistake, or the repository is private and your account can't see it | Copy the URL again from the `<> Code` button |
| `Connection timed out` with SSH | Your network blocks SSH, as some offices and universities do | [Use SSH through the HTTPS port](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port), or choose GitHub CLI |
| `git push` still asks for a username after you set up SSH | The project still has the HTTPS URL | Change it with `git remote set-url`, in [step 5](#5-use-the-ssh-url) |

> ⚠️ Did you share your private key by mistake? Delete it in [github.com/settings/keys](https://github.com/settings/keys) and create a new one. Deleting the message isn't enough.

## Next step

You're ready to work: continue with [how to start a project](https://4geeks.com/lesson/how-to-start-a-project).
