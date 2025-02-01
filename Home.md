 ## Manual Deployment to GitHub Pages

This guide provides a step-by-step approach for safely deploying a Vite project manually to GitHub Pages using the `gh-pages` branch.

---
## **Prerequisites**
- A GitHub repository with your project.
- Node.js and npm installed.
- Git installed and configured.
- Ensure your project has a `dist/` folder after building.

---
## **Step 1: Configure `vite.config.ts` for GitHub Pages**
Edit the `vite.config.ts` file to specify the correct base path:

```ts
import { defineConfig } from 'vite';

export default defineConfig({
  base: '/your-repo-name/', // Set this to match your GitHub repo name
});
```

---
## **Step 2: Build the Project**
Run the following command to generate the production build inside the `dist/` folder:

```sh
npm run build
```

---
## **Step 3: Validate Locally**
Before deploying, run the project locally to verify that everything works as expected:

```sh
npm run dev
```

This will start a local development server, and you can preview your site at:
```
http://localhost:5173/
```
Ensure that all pages, styles, and functionality are working correctly.

---
## **Step 4: Create and Switch to the `gh-pages` Branch**

```sh
git checkout --orphan gh-pages
```

This creates a new `gh-pages` branch without any history.

---
## **Step 5: Remove All Files Except `dist/`**
To avoid unnecessary files in your deployment, delete everything except `dist/`:

```sh
ls | grep -v dist | xargs rm -rf
mv dist/* .
rm -rf dist
```

If using Windows (PowerShell):
```sh
dir | Where-Object { $_.Name -ne 'dist' } | Remove-Item -Recurse -Force
Move-Item dist/* .
Remove-Item dist -Recurse -Force
```

---
## **Step 6: Commit and Push to `gh-pages`**
```sh
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages --force
```

This pushes the build files to `gh-pages`.

---
## **Step 7: Enable GitHub Pages**
1. Go to your GitHub repository.
2. Navigate to **Settings** > **Pages**.
3. Under **Branch**, select `gh-pages` and click **Save**.
4. Your project should be accessible at:
   ```
   https://your-github-username.github.io/your-repo-name/
   ```

---
## **Step 8: Verify Deployment**
After a few minutes, check the URL to ensure the site is live. If you encounter issues:
- Verify the `base` value in `vite.config.ts`.
- Check GitHub Pages settings.
- Ensure all files are properly pushed to `gh-pages`.

---
### 🎉 **Deployment Completed!**
Your Vite project is now hosted on GitHub Pages. You can repeat these steps whenever you need to update the site.
