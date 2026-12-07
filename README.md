# Muqadas Latif | DevOps Portfolio

A personal portfolio website served by a small Node.js (Express) server, deployed automatically to a Windows IIS server with a Jenkins pipeline.

## Pipeline Overview

```
Developer -> GitHub -> Jenkins -> IIS (Windows Server)
 (git push)  (code)   (build + copy)  (serves the site)
```

## Technologies

| Tool | Purpose |
|---|---|
| Node.js and npm | Run the app locally and install packages |
| Express | Small web server (`server.js`) |
| HTML and CSS | The portfolio page (`public/`) |
| Git and GitHub | Source code storage |
| Jenkins | CI/CD pipeline |
| IIS | Web server that serves the deployed site |

## Project Structure

```
.
├── public/            # Website files (index.html, style.css)
├── server.js          # Node.js server (local use)
├── package.json       # Project details and packages
├── package-lock.json  # Exact package versions
├── Jenkinsfile        # Pipeline definition
├── Dockerfile         # Docker image instructions (not used in this flow)
├── .dockerignore
└── README.md
```

## 1. Run Locally

**Requirements:** Node.js (LTS, Windows installer) and Git.

Open PowerShell in the project folder, then run:

```powershell
npm ci
node server.js
```

- `npm ci` installs the exact packages listed in `package-lock.json`.
- `node server.js` starts the website.

Open **http://localhost:3000** (use the port shown in the terminal if different). Press **Ctrl+C** to stop.

If PowerShell says "running scripts is disabled", run this once and try again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## 2. Push to GitHub

`node_modules/` must be listed in `.gitignore`; Jenkins recreates it on every build.

```powershell
git status
git add .
git commit -m "Your message"
git push
```

## 3. Prepare the Server (one time)

**Jenkins machine:**
- Node.js (Windows installer) installed
- Git for Windows installed, with `C:\Program Files\Git\bin` in the system Path (the pipeline uses `sh`)
- Jenkins restarted after installing both

**IIS folder** (PowerShell as Administrator):

```powershell
New-Item -ItemType Directory -Path C:\inetpub\MyPortfolio-NodeJS
```

The pipeline copies the project into this folder.

## 4. Jenkins Job (one time)

1. **New Item**, name it `NodeJS-Website-CICD-Windows-Server`, choose **Pipeline**, click **OK**.
2. Under **Pipeline**, set:
   - **Definition:** Pipeline script from SCM
   - **SCM:** Git
   - **Repository URL:** `https://github.com/MuqadasLatif/NodeJS-Website-CICD-Windows-Server.git`
   - **Credentials:** `github-pat`
   - **Branch:** `*/main`
   - **Script Path:** `Jenkinsfile`
3. Click **Save**.

The job name must match the workspace folder used in the `Jenkinsfile` copy path.

## 5. Jenkinsfile

```groovy
pipeline {
  agent any

  stages {
    stage ('Checkout') {
      steps {
        checkout scm
      }
    }

    stage ('Install') {
      steps {
        sh 'npm ci --omit=dev'
      }
    }

    stage ('Deploy') {
      steps {
        sh 'cp -r C:/Windows/system32/config/systemprofile/AppData/Local/Jenkins/.jenkins/workspace/NodeJS-Website-CICD-Windows-Server/* C:/inetpub/MyPortfolio-NodeJS/'
      }
    }
  }
}
```

| Stage | What it does |
|---|---|
| Checkout | Downloads the code from GitHub |
| Install | Installs the packages (`--omit=dev` skips development-only packages) |
| Deploy | Copies the project into the IIS folder |

## 6. Create the IIS Site (one time, after the first build)

The first build creates the `public` folder inside the IIS folder. Then, in **IIS Manager**:

1. Right-click **Sites**, choose **Add Website**.
2. Fill in:
   - **Site name:** `MyPortfolio-NodeJS`
   - **Physical path:** `C:\inetpub\MyPortfolio-NodeJS\public`
   - **Port:** `8083`
   - **Host name:** leave empty
3. Open **Application Pools**, select `MyPortfolio-NodeJS`, click **Basic Settings**, and set **.NET CLR version** to **No Managed Code**.

IIS serves the `public` folder as a static site, so it needs no Node.js or `web.config`.

## 7. Deploy and Check

1. Click **Build Now** in Jenkins. All stages should turn green.
2. Open **http://localhost:8083**. Press **Ctrl+F5** if an old page shows.

**For later changes:** edit files, then `git add .`, `git commit -m "..."`, `git push`, then **Build Now**.

## Troubleshooting

| Problem | Fix |
|---|---|
| `npm: command not found` in Jenkins | Install Node.js for Windows and restart the Jenkins service |
| `target ... is not a directory` | Create `C:\inetpub\MyPortfolio-NodeJS` (step 3) |
| `Access denied` creating the folder | Open PowerShell as Administrator |
| `Cannot find module 'express'` | Run `npm ci` in the project folder |
| 403 or 401 on the IIS site | Grant read access: `icacls C:\inetpub\MyPortfolio-NodeJS /grant "IIS_IUSRS:(OI)(CI)RX" "IUSR:(OI)(CI)RX"` |
| Old page after a build | Press Ctrl+F5 |

## Author

**Muqadas Latif** - Data Scientist | DevOps and Cloud Enthusiast
[LinkedIn](https://www.linkedin.com/in/muqadas-latif-data-scientist/) | [GitHub](https://github.com/MuqadasLatif)
