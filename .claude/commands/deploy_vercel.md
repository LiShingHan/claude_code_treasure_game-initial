Deploy this project to Vercel by following these steps:

1. Check if the Vercel CLI is installed by running `vercel --version`. If not installed, install it with `npm install -g vercel`.

2. Build the project first with `npm run build` and confirm the `build/` output directory exists.

3. Check if the user is already logged in to Vercel by running `vercel whoami`. If not logged in, tell the user to run `vercel login` in their terminal (it requires interactive browser auth), then wait for confirmation before proceeding.

4. Check if a `vercel.json` config file exists in the project root. If it does not exist, create one with the following content to correctly serve the Vite build output:
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "build",
  "framework": "vite"
}
```

5. Run `vercel --yes` to deploy to a preview URL (non-interactive, accepts defaults). Capture the deployment URL from the output.

6. Report the deployment URL to the user so they can view the project live on the internet.

Note: For a production deployment (custom domain / promote to production), run `vercel --prod --yes` instead.
