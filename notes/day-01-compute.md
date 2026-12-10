\#Downloading Azure CLI, github CLI and configuring it in powershell

\#Added assosiated branches and folders within this repository and pushed the document into the git.



Commands are as follows:



\#Installing Git, VS Code, Azure CLI and GitHub CLI.

\#For Windows (PowerShell)

winget install Git.Git

winget install Microsoft.VisualStudioCode

winget install Microsoft.AzureCLI

winget install GitHub.cli



\#Telling git who you are and signing in to Github and Azure.

git config --global user.name "Your Name"

git config --global user.email "you@example.com"

git config --global init.defaultBranch main

gh auth login          # choose GitHub.com, HTTPS, sign in with the browser

az login               # sign in to Azure

az bicep install       # installs the Bicep compiler



\#Creating the repository and a tidy skeleton, then push to git.

gh repo create azure-cloud-portfolio --public --clone --add-readme

cd azure-cloud-portfolio

"notes", "docs", "infra", "scripts", ".github/workflows" | ForEach-Object { New-Item -ItemType Directory -Path $\_ -Force; New-Item -ItemType File -Path "$\_/.gitkeep" -Force }

Set-Content -Path ".gitignore" -Value ".azure/", ".terraform/", "\*.tfstate", "\*.tfstate.\*", ".env", "\*.pem", "\*.key", "cred-\*.json"

git add -A

git commit -m "chore: repository skeleton"

git push



\#Learning the daily loop: branch, commit, push, pull request, squash merge and to use it everyday

git switch -c day-01-compute-notes

\# ... do your work ...

git add -A

git commit -m "docs: day 1 compute notes and scripts"

git push -u origin HEAD

gh pr create --fill

gh pr merge --squash --delete-branch

git switch main

git pull

