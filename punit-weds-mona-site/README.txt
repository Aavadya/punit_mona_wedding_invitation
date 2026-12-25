Punit Weds Mona - Vercel deployment

This site is a single self-contained HTML page. The invitation artwork, fonts and scripts are embedded in index.html.

Deploy:
1. Sign in to https://vercel.com/dashboard
2. Choose Add New -> Project -> Deploy from template? Instead use Add New -> Project -> Import Third-Party Git Repository if using GitHub, OR use Vercel CLI.

Simplest no-Git method (Vercel CLI):
- Install Node.js, then run: npm install -g vercel
- Open a terminal in this folder.
- Run: vercel
- Follow prompts; choose a new project named punit-weds-mona.
- For production deployment run: vercel --prod

Alternative: upload this folder to a new GitHub repository and import that repository in Vercel. Framework preset: Other; Build command: leave blank; Output directory: ./

After deployment, Vercel will provide a public URL. In Project Settings -> Domains, you can use a custom free vercel.app subdomain if available.
