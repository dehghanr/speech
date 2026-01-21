# Instructions for Uploading to GitHub

## Quick Upload Guide

### Option 1: Using GitHub Web Interface (Easiest)

1. **Navigate to your repository:**
   - Go to https://github.com/dehghanr/speech

2. **Upload files:**
   - Click "Add file" → "Upload files"
   - Drag and drop ALL files from the `github_upload` folder:
     - README.md
     - requirements.txt
     - LICENSE
     - notebooks/1_speech_transcription.ipynb
     - notebooks/2_transcript_analysis.ipynb
   - Or click "choose your files" to browse and select them

3. **Commit changes:**
   - Scroll down to "Commit changes"
   - Add commit message: "Add speech analysis code and documentation"
   - Click "Commit changes"

### Option 2: Using Git Command Line

1. **Navigate to this folder:**
   ```bash
   cd "Z:\UCLA projects\Speech for Frailty videos\Codes\github_upload"
   ```

2. **Initialize git (if not already done):**
   ```bash
   git init
   git remote add origin https://github.com/dehghanr/speech.git
   ```

3. **Add all files:**
   ```bash
   git add .
   ```

4. **Commit:**
   ```bash
   git commit -m "Add speech analysis code and documentation for MCI detection"
   ```

5. **Push to GitHub:**
   ```bash
   git push -u origin main
   ```
   
   (If the branch is named 'master' instead of 'main', use `git push -u origin master`)

## Important: Before You Upload

### ✅ Review and Update These Sections in README.md:

1. **Citation section** (lines ~215-230):
   - Add complete author list
   - Add journal name
   - Add DOI when available
   - Add publication year

2. **Contact section** (lines ~240-245):
   - Add your name
   - Add your institution
   - Add your email
   - Update GitHub username if different

3. **Abstract** (line ~235):
   - Verify it matches your final published abstract

### ✅ Review and Update LICENSE:
- Replace `[Your Name/Institution]` with your actual name/institution

## After Upload: Verify Your Repository

Visit https://github.com/dehghanr/speech and check:

- [ ] README displays correctly with all formatting
- [ ] Notebooks are viewable (GitHub renders Jupyter notebooks automatically)
- [ ] All files are present
- [ ] Links work correctly
- [ ] No sensitive data or file paths are exposed

## Recommended: Add a .gitignore File

Create a `.gitignore` file to prevent accidentally uploading data files:

```
# Data files
*.xlsx
*.xls
*.csv
*.mp3
*.wav

# Python cache
__pycache__/
*.py[cod]
*$py.class
.ipynb_checkpoints/

# Virtual environment
venv/
env/
ENV/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

Save this as `.gitignore` in the root of your repository.

## Questions or Issues?

If you encounter any problems:
1. Check that your GitHub authentication is set up
2. Make sure you have push access to the repository
3. Verify the repository URL is correct
4. Try refreshing your GitHub personal access token if using command line

---

**Note:** The `github_upload` folder contains ONLY the files ready for GitHub. Your original code files in the main folder remain unchanged as requested.

