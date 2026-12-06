# WTeam Website

Official WTeam community website.

## Features
- Responsive dark interface with orange accents
- WTeam project directory
- YouTube, Telegram and Twitch links
- Automatic GitHub Pages deployment through GitHub Actions

## Projects
- [WLauncher](https://github.com/WTeam-Community/WLauncher)
- [WCloud](https://github.com/WTeam-Community/wcloud)

## Deployment
The workflow in `.github/workflows/pages.yml` deploys the repository to GitHub Pages on every push to `main`.

In repository Settings → Pages, select **GitHub Actions** as the build and deployment source if it is not already selected.

## Note
GitHub Pages serves static files publicly. Minification or obfuscation can make source less readable, but cannot make browser-delivered code secret.