# 00 Repository setup

**Goal:** a version-controlled project repo.

## 1. Repository

1. Created the `KISIEL` repository on GitHub.
2. Generated an SSH key in WSL and added the **public** key to GitHub.
3. Started `ssh-agent` with `eval $(ssh-agent -s)`.
4. Pointed `~/.ssh/config` at the key file, so SSH picks the right key automatically.
5. Tested the connection, then cloned, committed and pushed:

```bash
git clone git@github.com:baldyga-services/KISIEL.git ~/KISIEL
cd ~/KISIEL
git add .
git commit -m "README"
git push origin main
```