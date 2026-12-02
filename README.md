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

Latest preview change: Young Reading's About copy now matches the revised Chinese text in the Work information sheet, with a matching English version. On desktop, the About paragraph aligns to the Role value column; labels stay aligned on the left. Source revision: 0a6a2138a6e82b4adf7dcfee9b2cf9587662c384.

## Live development

Open the source repository and create a Codespace on `preview/work-blur`:

https://github.com/zhongxin6882/Portfolio-2/tree/preview/work-blur

The devcontainer installs dependencies and starts Vite on port 5173. In the Codespaces **Ports** panel, open port 5173. Because the project Vite base is `/Portfolio-2/`, the app path may be `/Portfolio-2/` under the forwarded port.

Keep all experiments on `preview/work-blur`. Do not merge to `main` until the user explicitly approves production release.
