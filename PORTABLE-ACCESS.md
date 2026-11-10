# Portable project access

Project SSH credentials live in `.private/ssh/` and are excluded by `.gitignore`.
Do not force-add that folder or copy it into public backups.

- `./tools/samo-git fetch` and `./tools/samo-git push` use this project's GitHub key.
- `./tools/samo-vps` opens SSH as root at `10.68.0.1` using the project server key.
- The deploy-only key is retained separately as `samo-vps-deploy`.

On another computer, connect the SSD and make sure the TunnelDeck route to
`10.68.0.1` is active before using `./tools/samo-vps`. The SSH key alone does
not create that network route. The private credential folder is not encrypted
by the SSD volume; keep the drive physically secure and remove this folder if
the drive is lost.
