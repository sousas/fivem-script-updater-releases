# fivem-script-updater-releases

Installer releases of FiveM Script Updater. The app's "Check for updates" reads the latest published release here.

This repository holds **only installers**: each release has the `.exe`, its `.blockmap` and `latest.yml`. There is no
source code here. The code repository is separate and private.

- Releases are made only by the code repository's release workflow, from a tagged commit, and uploaded as a **draft**.
  The owner checks the draft and publishes it by hand. Drafts are never offered to the app.
- Never attach an installer built by hand.
- The app reads this repository without a token, so the app can only see its releases while it is **public**.
