## Current status - 24 December 2026

Option 13: User-created private GitHub repository, repository-scoped credentials entered privately, explicit upload authorization, readable history and encrypted recovery. The first genuine upload remains pending; do not disclose secrets.

**Public installation remains disabled.** [Current acceptance register](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v110-physical-acceptance.md) | [Live Web Wiki](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/)

---

**Historical records below:** old versions, numbering and installation instructions are retained as evidence, not current deployment instructions.

# Finalized interface - offline review

Option 12 opens GitHub Configuration Backup. Live private repository connection and uploads still require separate authorization.

[22-option interface](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/interface/) | [Colored previews](https://sw3defy.github.io/Creality-Helper-Script-Wiki-K2-Plus/helper-script/interface-preview.html) | [Source and dispatch](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/545a01a766368e7b6e52ed929d3e046293f9cab1/docs/interface-finalization.md)

Public installation remains disabled. Earlier entries below are historical.

---

## Guided setup — v94 development candidate

Core 0.3.90-dev / recovery v93 remains installed. The offline v94 candidate adds numbered backup actions, guided first setup and clearer history selection. Public installation remains disabled.

Create a private repository initialized with a README and a fine-grained token limited to that repository with Contents read/write. Install Option 14 with Git, and age if using encrypted recovery. In Option 17, enter the URL and token, select files separately for readable or encrypted backup, then confirm the initial upload. Automatic backups require separate consent. Review readable files for secrets before upload. Keep the age private identity off the printer and outside GitHub. Option 19 remains an independent full local backup; Option 20 imports a selected version for review without changing native files.

[Current setup and limits](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/6347b63421d813e0e8be57b0d2013d56cee49179/docs/option17-github-backup.md) · [Development candidate](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/releases/tag/core-v0.3.91-dev)

Earlier status below is historical.


## Physical Git history correction — 19 December 2026

The v82 private Git namespace created and read back a synthetic sanitized history successfully. No real configuration, credentials or remote repository were used. Live setup and upload require separate authorization.

# GitHub Configuration Backup

## Current scope — 19 December 2026

Synthetic encrypted recovery passed independent decryption and Option 20
review. Full Git history failed because the private chroot lacked a random
device. The v81 offline candidate corrects this with a private read-only
device binding. Live GitHub setup and upload require separate authorization
for a user-owned private repository. No actual configuration was uploaded.

[Physical report](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-physical-acceptance.md) · [Offline correction](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v81-functional-review.md)

Earlier instructions below are historical.

## Current setup — v80 offline candidate

Create your own private repository initialized with a README and a fine-grained
token restricted to it with Contents read/write. Install Option 14 with Git,
or Git and age for encrypted recovery. In Option 17, set up the repository,
choose files separately for readable and encrypted backups, and confirm the
initial upload. Automatic backups require separate consent.

Read the displayed exclusions and review readable file contents locally.
For encrypted recovery, provide only the age public recipient. Keep independent
copies of the private identity off the printer and outside GitHub. Losing it
can make recovery impossible. Option 20 imports verified files for review;
native application remains separately gated. No force pushes are used.

[Complete setup and limitations](https://github.com/sw3defy/Creality-Helper-Script-K2-Plus/blob/development/stock-first/docs/v80-functional-review.md)

Earlier instructions below are historical.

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
