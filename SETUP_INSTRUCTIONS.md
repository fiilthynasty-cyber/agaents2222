# NexusAI Command Center - Setup Instructions

## Quick Setup for Windows

### Step 1: Open PowerShell in your agent22 folder
```powershell
cd C:\Users\twoko\agent22
```

### Step 2: Create folder structure
```powershell
New-Item -ItemType Directory -Force -Path "src/components"
New-Item -ItemType Directory -Force -Path "src/utils"
New-Item -ItemType Directory -Force -Path "src/types"
New-Item -ItemType Directory -Force -Path "src/data"
```

### Step 3: Initialize npm and install dependencies
```powershell
npm init -y
npm install react react-dom lucide-react recharts clsx tailwind-merge
npm install -D vite @vitejs/plugin-react typescript @types/react @types/react-dom tailwindcss postcss autoprefixer
```

### Step 4: Copy all the files from this project into your folder

You need to copy each file from this editor into your local folder.

### Step 5: Push to GitHub
```powershell
git add .
git commit -m "NexusAI Command Center - Full AI Agent Team Dashboard"
git push origin main
```

### Step 6: Deploy on Vercel
1. Go to vercel.com/new
2. Import your GitHub repo: fiilthynasty-cyber/agent22
3. Framework: Vite
4. Build Command: npm run build
5. Output Directory: dist
6. Click Deploy!
