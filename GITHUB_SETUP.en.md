# Set up GitHub with an SSH key and clone to your Desktop

[Монгол](GITHUB_SETUP.md) · [Course instructions](README.en.md)

This guide starts from zero. You will create a GitHub account, make an SSH key on your own Mac, add the public key to GitHub, test the connection, and clone your repository into your Desktop folder. You do not need GitHub CLI (`gh`) or any installer. Everything uses two tools macOS already has: **Terminal**, `ssh-keygen`, `ssh` and `git`.

## 1. Create a GitHub account

1. Open [github.com/signup](https://github.com/signup) in your browser. If you already have an account, [sign in](https://github.com/login) and go to section 2.
2. Enter an email address you can access, choose a username, and create a unique password. Your username appears on your GitHub profile.
3. Follow GitHub’s verification steps. If GitHub emails you a verification link or code, follow the instructions on GitHub. Check your spam folder if the email is missing.
4. Once signed in, select your profile picture in the upper-right corner, then **Your profile**. You can share your username or profile link with your teacher if asked. Keep your password, verification codes, and access tokens private.

## 2. Open the repository your teacher gave you

1. While signed in to GitHub, open the link your teacher sent. If you received an invitation to a private repository, select **Accept invitation** first.
2. If your teacher already made a private working repository for you, use that repository directly. Follow section 3 only when your teacher asks you to fork the assigned repository.

### Fork only if your teacher asks (otherwise skip to section 4)

A fork is your own copy on GitHub that stays linked to the original repository.

1. On the repository page, select **Fork** in the upper-right area.
2. Under **Owner**, choose your GitHub account unless your teacher specifies another owner. Keep the default repository name and **Copy the DEFAULT branch only** setting unless your teacher gives different instructions.
3. Select **Create fork**.
4. On the new page, check that the selected owner appears at the top and **forked from** lists the original repository. Share the fork link if your teacher asks for it.

**If the link fails or the Fork button is missing**, check that you’re signed in to the correct account and have accepted any invitation. The organization may restrict forks of private repositories. Ask your teacher to confirm your access and which repository to work in.

## 3. Understand the SSH key pair

An SSH key is two files that work as a pair:

- **Private key** (`~/.ssh/id_ed25519`): stays on your Mac only. Never copy it, send it, or share it with anyone. Your computer uses it to prove who you are.
- **Public key** (`~/.ssh/id_ed25519.pub`): safe to give to GitHub. You add it to your GitHub account once. GitHub uses it to recognize your Mac.

After you add the public key, Terminal can talk to GitHub without asking for your GitHub password each time.

## 4. Create your SSH key in Terminal

1. Press `⌘ Space`, type `Terminal`, and press Return. A window opens with a prompt such as `yourname@MacBook ~ %`. Type commands only after the `%`.
2. Go to your Desktop workspace. Create it if it does not exist yet:

   ```bash
   mkdir -p ~/Desktop/student_exercises/vip_fullstack
   cd ~/Desktop/student_exercises/vip_fullstack
   pwd
   ```

   `pwd` should end in `/Desktop/student_exercises/vip_fullstack`.
3. Create the key. Replace the email with the email of your GitHub account:

   ```bash
   ssh-keygen -t ed25519 -C "your.email@example.com"
   ```

4. Answer the prompts:

   - `Enter file in which to save the key (/Users/you/.ssh/id_ed25519):` → press **Return**. Use the default location.
   - If it says the key already exists and asks to overwrite, type `n` and press Return. Keep your existing key and go to section 5.
   - `Enter passphrase (empty for no passphrase):` → press **Return** for no passphrase. If you choose a passphrase, you will not see the characters while typing; remember it. You can also press Return twice to skip it.
   - `Enter same passphrase again:` → press **Return** again.
5. When you see a random-art box and `Your identification has been saved in /Users/you/.ssh/id_ed25519`, the key was created. The `.pub` file is your public key.

## 5. Copy your public key

1. Print the public key:

   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```

2. Terminal prints one long line that starts with `ssh-ed25519` and ends with your email. Select the entire line and copy it with `⌘C`.
3. Do **not** run `cat ~/.ssh/id_ed25519` (without `.pub`). That is the private key and must stay secret.

## 6. Add the public key to GitHub

1. In your browser, open [github.com](https://github.com/) and sign in.
2. Select your profile picture in the upper-right corner, then **Settings**.
3. In the left sidebar, select **SSH and GPG keys**.
4. Select **New SSH key**.
5. **Title**: type `My Mac` (or your computer’s name).
6. **Key type**: keep **Authentication Key**.
7. **Key**: paste the line you copied. It must start with `ssh-ed25519`. Do not add spaces or extra lines.
8. Select **Add SSH key**. If GitHub asks, confirm your password or two-factor code.
9. GitHub now lists the key under **SSH keys**.

## 7. Test the connection

1. In Terminal, run:

   ```bash
   ssh -T git@github.com
   ```

2. The first time, Terminal asks:

   ```text
   Are you sure you want to continue connecting (yes/no/[fingerprint])?
   ```

   Type `yes` and press Return.

3. Success looks like:

   ```text
   Hi yourusername! You've successfully authenticated, but GitHub does not provide shell access.
   ```

   This message is normal. It means your key works.

4. If you see `Permission denied (publickey)`, GitHub did not accept the key. Repeat sections 5 and 6 and make sure you pasted the `.pub` line.

## 8. Clone your repository to your Desktop

1. On GitHub, open your assigned repository. If your teacher gave you a fork, open your fork.
2. Select the green **Code** button, open the **SSH** tab and copy the address. For the starter it is `git@github.com:iCode-Academy/vip-fullstack-starter.git`. If you forked the repository, open your fork instead and replace `iCode-Academy` with your GitHub username: `git@github.com:YOUR-GITHUB-USERNAME/vip-fullstack-starter.git`.
3. In Terminal, run these lines one at a time:

   ```bash
   cd ~/Desktop/student_exercises/vip_fullstack
   git clone git@github.com:iCode-Academy/vip-fullstack-starter.git
   cd vip-fullstack-starter
   pwd
   git remote -v
   ls
   ```

   - `pwd` should end in `/Desktop/student_exercises/vip_fullstack/vip-fullstack-starter`.
   - `git remote -v` should show `origin` with `git@github.com:iCode-Academy/vip-fullstack-starter.git`.
   - `ls` shows your repository files.
4. If `git clone` says `fatal: destination path 'vip-fullstack-starter' already exists`, the folder is already on your Desktop. Skip the clone line and just run `cd vip-fullstack-starter`.
5. Open the folder in VS Code: **File → Open Folder** → choose `Desktop/student_exercises/vip_fullstack/vip-fullstack-starter`.
6. You are ready for the Monday lesson. Create your branch inside `vip-fullstack-starter`:

   ```bash
   git switch -c week-01-day-01
   ```

## If something goes wrong

| What you see | What to do |
|---|---|
| `command not found: gh` | You do not need `gh`. Use `ssh-keygen`, `ssh -T git@github.com` and `git clone` as above. |
| `ssh-keygen: command not found` | Run `xcode-select --install`, finish the Apple Command Line Tools install, then open a new Terminal window. |
| `Permission denied (publickey)` | Copy `cat ~/.ssh/id_ed25519.pub` again and make sure the whole line is saved in GitHub → Settings → SSH and GPG keys. |
| `Host key verification failed` | Run `ssh -T git@github.com` again and type `yes` at the fingerprint question. |
| `Repository not found` | Accept the teacher’s invitation, check the spelling of the repository name, and confirm the SSH address from the **Code → SSH** button. |
| `Enter passphrase` appears on every push | You chose a passphrase when creating the key; type it when asked (it stays invisible). |
| `fatal: destination path already exists` | The folder is already on your Desktop. Run `cd vip-fullstack-starter` instead of cloning again. |
| Clipboard shows nothing after `cat` | Run `cat ~/.ssh/id_ed25519.pub` again and select the entire single line, starting with `ssh-ed25519`. |

## Ask an AI tutor to guide you

Give your AI tutor this guide and paste the prompt below.

> I’m new to GitHub and Terminal. Use this guide to coach me in English, one step at a time. I need to create an SSH key with ssh-keygen on my Mac, add the public key to GitHub, test it with ssh -T git@github.com, and clone my repository into ~/Desktop/student_exercises/vip_fullstack. Do not suggest gh or GitHub CLI; we use ssh-keygen, ssh and git only. First ask whether I already have a GitHub account and whether I should fork or use my own private repository. Then give me one command at a time, explain what it does, and after each step ask what I see and wait for my reply. If I get an error, explain what it means and give me one fix at a time. Never ask me for my password, verification code, or private key.

[GitHub’s account guide](https://docs.github.com/en/account-and-profile/how-tos/account-management/creating-an-account-on-github) · [Forking guide](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo) · [Generating an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) · [Adding an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) · [Testing SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/testing-your-ssh-connection) · [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
