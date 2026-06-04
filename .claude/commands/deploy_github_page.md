# Deploy to GitHub Pages

This command deploys the treasure hunt game to GitHub Pages with automatic repository setup and authentication handling.

## Automated Deployment Process

Claude will automatically handle:
1. Authentication verification and GitHub CLI login
2. Repository creation or validation
3. Remote URL configuration
4. Vite base path configuration
5. Build and deployment

## Command Logic

```bash
# Step 1: Check authentication status
gh auth status

# Step 2: If not authenticated, login
gh auth login

# Step 3: Check current git remote and permissions
git remote -v
gh repo list

# Step 4: Handle repository access issues
# If permission denied to current remote:
#   - Check if user owns a repository with same name
#   - If not, create new repository: gh repo create REPO_NAME --public
#   - Update remote URL: git remote set-url origin https://github.com/USERNAME/REPO_NAME.git

# Step 5: Verify/update Vite configuration
# Ensure vite.config.ts has correct base path: base: '/REPO_NAME/'

# Step 6: Build and deploy
npm run build
npm install --save-dev gh-pages
git push -u origin current-branch  # Push code first
npx gh-pages -d build -b gh-pages  # Deploy to gh-pages branch

# Step 7: Display completion message
echo "🚀 Deployment complete! Your game will be available at:"
echo "https://USERNAME.github.io/REPO_NAME"
echo ""
echo "Note: It may take a few minutes for the site to be live."
```

## What This Does

1. Verifies GitHub authentication and logs in if needed
2. Checks repository access and creates new repo if permission denied
3. Updates remote URL to point to the correct repository
4. Configures Vite base path so assets load correctly on GitHub Pages
5. Builds the project and deploys the `build/` folder to the `gh-pages` branch
