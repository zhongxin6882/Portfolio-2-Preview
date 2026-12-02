# Portfolio-2 Preview

This repository hosts an isolated GitHub Pages preview for the Portfolio-2 project.

- Source repository: https://github.com/zhongxin6882/Portfolio-2
- Source branch: `preview/work-blur`
- Production repository and branch: `zhongxin6882/Portfolio-2` / `main` (not modified or deployed by this preview workflow)
- Build: Vite + Node.js 22
- Pages base path: `/Portfolio-2-Preview/`

## Deployment

The GitHub Actions workflow in `.github/workflows/deploy-preview.yml` checks out the source preview branch, installs dependencies, builds the site with the preview repository base path, and deploys `source/dist` to GitHub Pages.

After enabling Pages for this repository with **Settings → Pages → Build and deployment → Source: GitHub Actions**, run the **Build and deploy Portfolio-2 preview** workflow from the Actions tab.

The workflow can also be started manually after subsequent changes to `preview/work-blur`.

Latest preview change: Work index divider spacing is now 16px above and below; the left About label is 14px. The right-side “’25 showreel” link is renamed “PLAYGROUND ↗” and still navigates to playground.html. NEON HOUND swatches now reflect its cover artwork: graphite, orange and cyan. On mobile project details, the info block top padding is reduced from 90px to 48px to bring About and the Project Type/Year fields closer to the top. Source branch: preview/work-blur.

## Live development

Open the source repository and create a Codespace on `preview/work-blur`:

https://github.com/zhongxin6882/Portfolio-2/tree/preview/work-blur

The devcontainer installs dependencies and starts Vite on port 5173. In the Codespaces **Ports** panel, open port 5173. Because the project Vite base is `/Portfolio-2/`, the app path may be `/Portfolio-2/` under the forwarded port.

Keep all experiments on `preview/work-blur`. Do not merge to `main` until the user explicitly approves production release.
