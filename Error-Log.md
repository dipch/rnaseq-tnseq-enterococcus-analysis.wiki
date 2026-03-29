# Error Log

This page documents technical issues encountered during the project and their solutions.

---
## [2026-03-25] Error opening terminal: xterm-ghostty
**Issue:** When connecting to UPPMAX via SSH using the Ghostty terminal emulator, using interactive programs like `nano` or `vim` resulted in the error: `Error opening terminal: xterm-ghostty`.
**Cause:** The remote server (UPPMAX) does not have the terminfo definition for `xterm-ghostty`.
**Solution:** Push the terminfo from the local machine to the remote server.
**Action:** Created `helper-scripts/push_ghostty_terminfo.sh` which uses `infocmp` and `tic` to transfer the terminfo.
```bash
infocmp -x xterm-ghostty | ssh <remote_host> -- tic -x -
```
**Reference:** [Issue #1](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/issues/1), Commit: `8103eb1`

---

## [2026-03-25] Permission denied (publickey) on UPPMAX
**Issue:** Attempting to `git clone` or `git push` from the UPPMAX terminal resulted in `Permission denied (publickey)` despite having SSH keys set up on the local machine.
**Cause:** The remote session did not have access to the local SSH keys, and the SSH agent was not being forwarded.
**Solution:** Enable SSH agent forwarding and ensure keys are added to the local agent.
**Action:** 
1. Added `ForwardAgent yes` to the UPPMAX host block in `~/.ssh/config` on the local machine.
2. Added keys to the local agent using `ssh-add ~/.ssh/id_ed25519`.
3. Configured `~/.ssh/config` to automatically add keys to the agent:
```ssh
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
```
**Reference:** [Issue #2](https://github.com/dipch/rnaseq-tnseq-enterococcus-analysis/issues/2), Commit: `8771f6b`
