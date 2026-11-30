# AGENTS.md

Personal Neovim config, forked from kickstart.nvim. The fork is public.

## Privacy

- Never commit secrets: tokens, API keys, passwords, `.env` files, private hostnames or IPs.
- Never commit personal details: email addresses, real names beyond the repo owner, employer or client names, or private project names.
- Put machine-specific or private settings in an untracked file, such as `lua/custom/private.lua`, and add it to `.gitignore`.
- Before committing, check the diff for anything in the rules above.

## Upstream

- `upstream` is kickstart.nvim. `origin` is the personal fork.
- Keep personal customizations in `lua/custom/` where possible, so upstream changes merge cleanly.
