# GitHub Configuration Backup

Option 17 is an offline v79 candidate, not physically accepted. It uses
Option 14's optional private Git installation. Option 19 remains usable without
GitHub or Entware. Option 20 reviews selected snapshots before any separately
authorized native restoration.

1. Create your own private GitHub repository initialized with a README.
2. Create a fine-grained token restricted to that repository with Contents
   read/write access. Use Setup in Option 17 to enter the repository URL and token.
3. Verify access, then confirm the initial backup. Automatic backups require
   separate opt-in. Disconnect preserves local and remote history.

Only reconstructed, allowlisted numeric settings enter the new history. Raw
configuration, credentials and private keys are excluded. The token is stored
outside the backup directory. Repository ownership, private visibility and
write access must be verified before an upload. No force pushes are performed.

[Implementation and limitations](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v79-functional-review.md)
