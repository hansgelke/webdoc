# Opening a GitHub Account

Creating a GitHub account is free and takes a few minutes. You need an email address you can access.

## Sign-up Steps

1. Go to **github.com** and click **Sign up** in the top-right corner.
2. Enter your **email address**, a **password** (at least 15 characters, or at least 8 with a number and a lowercase letter), and a **username**.
   - The username will appear in your repository URLs, e.g. `github.com/hans-xyz/blueline`, so choose one you're happy to keep.
3. Choose your **country/region** and whether you want product emails.
4. Complete the **verification puzzle** to show you're not a bot.
5. GitHub sends a **launch code** to your email. Enter it to confirm your address.
6. You may be asked a few optional questions about how you plan to use GitHub. You can skip them. Then pick the **Free** plan, which includes unlimited public and private repositories.

## After Signing Up

### 1. Turn on Two-Factor Authentication

Go to **Settings → Password and authentication**. GitHub requires 2FA for accounts that contribute code, so it's easiest to set it up now with an authenticator app.

### 2. Add Your SSH Key

If you don't have a key yet, create one on your Linux machine:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
cat ~/.ssh/id_ed25519.pub
```

Paste the output of the second command into GitHub under **Settings → SSH and GPG keys → New SSH key**.

Test the connection:

```bash
ssh -T git@github.com
```

### 3. Set Your Git Identity

Set your name and email locally so your commits are linked to your account:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

If you want to keep your email private, GitHub offers a `...@users.noreply.github.com` address under **Settings → Emails**. You can use that one instead.

## Next Step

Once that's done, you can create repositories as described in `new_git_repository.md`.
