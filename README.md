# Ecom Profit Command Center

A GitHub-ready static web app prototype for an ecommerce seller dashboard focused on profit, cash flow, channel performance, expenses, and planning.

## Included

- `index.html` — production-release frontend prototype

- `Dockerfile` — local Docker test setup

- `.gitignore` — basic repository hygiene

## Deploy on GitHub Pages

1. Create a new GitHub repository.

2. Upload all files in this folder to the repository root.

3. Commit and push to the `main` branch.

4. In GitHub, open **Settings \> Pages**.

5. Under **Build and deployment**, set:

   - **Source:** Deploy from a branch

   - **Branch:** `main`

   - **Folder:** `/ (root)`

6. Save and wait for GitHub Pages to publish the site.

Your app will be available at:

```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

## Local test with Docker

```
docker build -t ecom-profit-command-center .  
docker run --rm -p 8080:80 ecom-profit-command-center
```

Then open `http://localhost:8080`.

## Notes

- This release is a static frontend prototype.

- No backend or database is required for GitHub Pages deployment.

- For a future full-stack release, keep GitHub Pages for the frontend and deploy the API separately.

