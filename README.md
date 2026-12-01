# 1. Check Git version
git --version

# 2. Configure username and email
git config --global user.name "Your Name"
git config --global user.email "your-email@gmail.com"

# 3. Check Git configuration
git config --global --list

# 4. Initialize Git repository
git init

# 5. Check repository status
git status

# 6. Add all project files
git add .

# 7. Commit project files
git commit -m "Initial Java application"

# 8. Connect GitHub repository
git remote add origin https://github.com/USERNAME/github-cicd-demo.git

# 9. Rename branch
git branch -M master

# 10. Push project to GitHub
git push -u origin master

# 11. Add GitHub Actions workflow
git add .

# 12. Commit workflow
git commit -m "Add GitHub Actions pipeline"

# 13. Push workflow to GitHub
git push
