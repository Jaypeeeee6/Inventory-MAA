# How to Upload Your Django Project to GitHub

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name**: `InventorySystem` (or your preferred name)
   - **Description**: "Django Inventory System with PostgreSQL"
   - Choose **Public** or **Private**
   - **DO NOT** check "Initialize with README" (you already have one)
   - **DO NOT** add .gitignore or license (we'll add them)
5. Click **"Create repository"**

## Step 2: Initialize Git in Your Project

Open PowerShell or Command Prompt in your project directory and run:

```bash
# Initialize git repository
git init

# Add all files
git add .

# Make your first commit
git commit -m "Initial commit: Django project with PostgreSQL connection"
```

## Step 3: Connect to GitHub Repository

After creating the repository on GitHub, you'll see instructions. Use these commands:

```bash
# Add GitHub repository as remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/InventorySystem.git

# Rename branch to main (if needed)
git branch -M main

# Push your code to GitHub
git push -u origin main
```

## Complete Step-by-Step Commands

Copy and paste these commands one by one (replace `YOUR_USERNAME` with your GitHub username):

```bash
# 1. Initialize git
git init

# 2. Add all files
git add .

# 3. Commit files
git commit -m "Initial commit: Django Inventory System"

# 4. Add GitHub remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/InventorySystem.git

# 5. Push to GitHub
git branch -M main
git push -u origin main
```

## Important Notes

### Before Pushing:
- ✅ Make sure `.env` file is in `.gitignore` (already added)
- ✅ Virtual environment folder is ignored (already added)
- ✅ Database files are ignored (already added)
- ✅ Sensitive information is not committed

### After Pushing:
- Share the repository URL with your team
- Team members can clone it: `git clone https://github.com/YOUR_USERNAME/InventorySystem.git`
- Each team member needs to:
  1. Create their own `.env` file with database credentials
  2. Set up their virtual environment
  3. Install dependencies: `pip install -r requirements.txt`

## Updating Your Repository Later

When you make changes:

```bash
# Add changed files
git add .

# Commit changes
git commit -m "Description of your changes"

# Push to GitHub
git push
```

## Troubleshooting

- **"Repository not found"**: Check your GitHub username and repository name
- **"Authentication failed"**: You may need to use a Personal Access Token instead of password
- **"Permission denied"**: Make sure you have write access to the repository
- **Large files error**: The `.gitignore` should prevent this, but if you see it, check what files are being tracked

## Using GitHub Desktop (Alternative - Easier)

If you prefer a graphical interface:

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Sign in with your GitHub account
3. Click **"File" → "Add Local Repository"**
4. Select your project folder
5. Click **"Publish repository"** to upload to GitHub

