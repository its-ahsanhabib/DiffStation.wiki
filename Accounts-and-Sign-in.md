# Accounts and sign-in

Signing in lets DiffStation list your repositories when cloning, show pull requests and issues, publish and fork, and fetch, pull and push over HTTPS without asking for a password. Everything is under **Settings → Accounts**.

Tokens are stored encrypted by your system: Windows DPAPI, the macOS Keychain, or libsecret / KWallet on Linux. If the system has no secure storage, tokens are kept in memory only, so you sign in again after restarting. Tokens are sent only to the server they belong to, never written to `.git/config`, and never put on a command line.

## GitHub

Click **Sign in to GitHub** in the toolbar. DiffStation shows a short code. Enter it at github.com/login/device and approve. Private repositories then work over HTTPS with no extra setup.

GitHub's approval page names DiffStation's organization as the app's owner, and the place you're signing in from. The token is made for your account and stays on your computer: nobody else, including the app's developers, gets access to your account.

To sign out, use **Settings → Accounts**. That deletes the token from this computer. To revoke it on GitHub as well, go to GitHub → **Settings → Applications → Authorized OAuth Apps → DiffStation → Revoke**.

## GitHub Enterprise Server

Sign in with your server's address and a **personal access token** with the `repo`, `workflow` and `read:org` scopes. The form links to your server's token page with those scopes filled in. Only `https://` addresses are accepted.

## GitLab, Gitea / Forgejo and Bitbucket Cloud

**Settings → Accounts → Add an account or server**, then pick the service:

| Service | You enter | Token permissions |
|---|---|---|
| GitLab (gitlab.com or your own) | server address, personal access token | `api`, `read_user`, `write_repository` |
| Gitea / Forgejo (Codeberg or your own) | server address, access token | `read:user`, and read and write on `repository` and `issue` |
| Bitbucket Cloud | Atlassian account email, API token | read user, read and write repositories, pull requests, read issues |

DiffStation checks the token with the server before saving it. One account per server; signing in again replaces it. Bitbucket Data Center (self-hosted Bitbucket) isn't supported.

## Any other Git server

For a server without one of these APIs: **Add an account or server → Other Git server**, with its address and your user name and a password or token. The address can be a whole server, a folder or one repository. Git then clones, fetches, pulls and pushes there over HTTPS without asking.

## SSH keys

**Settings → Accounts → SSH keys** can:

- **create** an ed25519 key,
- **add** a key you already have,
- **copy** a public key, to paste into your server's SSH key settings.

Git then signs in to `git@…` addresses with no password. Keys DiffStation creates live in its own data folder, and deleting one there deletes its files. Your keys in `~/.ssh` keep working too.

DiffStation never writes to `~/.ssh`: servers it connects to are remembered in its own known-hosts file. If you've set your own SSH command (`core.sshCommand`), DiffStation leaves SSH to it.
