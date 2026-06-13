Deploy this project to Vercel and return the live URL.

Steps:
1. Install Vercel CLI globally if not already installed: `npm install -g vercel`
2. Run `npm run build` to produce the production build in `/build`
3. Run `vercel --prod --yes` from the project root to deploy (use `--yes` to accept defaults non-interactively)
4. Parse the deployment URL from the command output and present it clearly to the user

Important notes:
- The build output directory is `build` (as set in vite.config.ts)
- If `vercel` prompts for login or project linking that requires interactive input, tell the user to run `! vercel login` first, then retry `/deploy-vercel`
- After a successful deploy, show the production URL on its own line so the user can click it
