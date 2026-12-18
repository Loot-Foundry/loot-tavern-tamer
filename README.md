# My New Module


## Installation

```
cd my-new-module && bun install
```

## Scripts

| Script | Description |
|--------|-------------|
| `dev` | Start the development server with HMR |
| `build` | Build the module for production |
| `symlink` | Symlink the module to your Foundry data directory |
| `extract` | Extract Foundry compendium packs |

## Resources

D&D5e Wiki: https://github.com/foundryvtt/dnd5e/wiki
D&D5e Specific Module Flags: https://github.com/foundryvtt/dnd5e/wiki/Module-Registration

## GitHub Workflow

This module uses GitHub Actions to automate releases. When a new release is created, the workflow will build the module and create a release with the built files.

Make sure to set the following secrets in your GitHub repository:
- `FTP_SERVER` - The FTP server address
- `FTP_USERNAME` - The FTP username
- `FTP_PASSWORD` - The FTP password
- `DISCORD_WEBHOOK` - The Discord webhook URL for notifications

The workflow file can be found at `.github/workflows/main.yml`.

## Setting this repo up

To link this to an **existing** GitHub repository, run:
```
  git remote add origin https://github.com/Loot-Foundry/my-new-module.git
  git branch -M main
  git push -u origin main
```