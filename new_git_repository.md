# Adding a New Repository via the Git Web Interface

Almost every git web interface works the same way: you create an empty repository on the server, then connect your local project to it. The menu labels differ a little between platforms.

## GitHub

1. Sign in and click the **+** in the top-right corner, then **New repository**.
2. Choose the **owner** (you or an organisation) and enter a **repository name**.
3. Optionally add a description, and pick **Public** or **Private**.
4. If you already have a local project, leave "Add a README", ".gitignore" and "license" **unchecked**. An empty repo avoids a merge conflict on your first push.
5. Click **Create repository**. GitHub then shows the commands to connect it.

## GitLab

1. Click **+** (or **New project** on your dashboard), then **Create blank project**.
2. Enter a project name, choose the namespace (your user or a group) and the visibility level.
3. Uncheck **Initialize repository with a README** if you'll push existing code.
4. Click **Create project**.

## Gitea / Forgejo (self-hosted)

1. Click **+** in the top-right, then **New Repository**.
2. Set the owner, name and visibility. Leave "Initialize Repository" unchecked if you'll push existing code.
3. Click **Create Repository**.

## Connecting Your Local Project

Once the empty repo exists, copy its URL from the page (SSH or HTTPS) and run this in your project folder:

```bash
git init                      # only if it isn't a git repo yet
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:USER/REPO.git
git push -u origin main
```

If you ticked "Add a README" when you created the repo, run this before the first push to merge it in:

```bash
git pull --rebase origin main
```

## Authentication

- **SSH:** your public key (e.g. `~/.ssh/id_ed25519.pub`) has to be added under your account's **Settings → SSH keys** first.
- **HTTPS:** GitHub and GitLab expect a **personal access token** instead of your password.
