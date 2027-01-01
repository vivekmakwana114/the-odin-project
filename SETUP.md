
# The Odin Project - Development Environment Setup

This document contains the steps to configure my development environment on a new Windows PC.

Last updated: December 2026

## 1. Install Windows Subsystem for Linux (WSL 2)

Open PowerShell as Administrator.

Check whether WSL is installed:

```powershell
wsl --version
```

Install Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Restart Windows if requested.

Check installed Linux distributions:

```powershell
wsl --list --verbose
```

Make sure Ubuntu is using WSL 2:

```powershell
wsl --set-version Ubuntu 2
```

## 2. Configure Ubuntu

Open Ubuntu from the Windows Start menu.

Create a Linux username and password when prompted.

Update Ubuntu packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install essential development tools:

```bash
sudo apt install -y curl git build-essential
```

## 3. Create the Development Directory

Keep development projects inside the Linux filesystem.

```bash
mkdir -p ~/projects
cd ~/projects
```

Avoid keeping active development projects inside `/mnt/c/`.

## 4. Install Git

Check Git:

```bash
git --version
```

Configure Git identity:

```bash
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Set the default branch:

```bash
git config --global init.defaultBranch main
```

Verify configuration:

```bash
git config --global --list
```

## 5. Configure GitHub SSH Authentication

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "YOUR_GITHUB_EMAIL"
```

Press Enter to accept the default file location.

Start the SSH agent:

```bash
eval "$(ssh-agent -s)"
```

Add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the public key and add it to:

https://github.com/settings/ssh/new

Test the connection:

```bash
ssh -T git@github.com
```

## 6. Install NVM (Node Version Manager)

Install NVM:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
```

Load NVM in the current terminal if necessary:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```

Install the latest Node.js LTS version:

```bash
nvm install --lts
```

Set it as the default:

```bash
nvm alias default 'lts/*'
nvm use --lts
```

Verify:

```bash
node -v
npm -v
nvm --version
```

## 7. Clone The Odin Project Repository

Move to the projects directory:

```bash
cd ~/projects
```

Clone the repository:

```bash
git clone git@github.com:vivekmakwana114/the-odin-project.git
```

Open the project:

```bash
cd ~/projects/the-odin-project
```

Verify:

```bash
git status
git remote -v
```

## 8. Project Directory Structure

```text
the-odin-project/
│
├── README.md
├── SETUP.md
│
├── foundations/
│
└── full-stack-javascript/
```

All exercises and projects should be stored in their respective curriculum directories.

## 9. Common Git Commands

Check repository status:

```bash
git status
```

Stage changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Describe your changes"
```

Push changes:

```bash
git push
```

Pull latest changes:

```bash
git pull
```

View commit history:

```bash
git log --oneline
```

## 10. Development Environment Verification

Run these commands:

```bash
git --version
node -v
npm -v
nvm --version
pwd
```

Confirm that:

- Ubuntu is running under WSL 2.
- Git is installed and configured.
- GitHub SSH authentication works.
- Node.js and npm are installed.
- The Odin Project repository is cloned.
- Projects are stored inside the Linux filesystem.

## Setup Complete

My development environment is ready for The Odin Project curriculum.

## Folder and File Creation Commands 

- ```mkdir foundations```
- ```mkdir full-stack-javascript```

- ```touch README.md```
- ```nano README.md```

- Save the file with - ctrl+o 
- Press ENTER
- Close the file with - ctrl+x
- Direct write to file :
	```echo "# YOUR Text goes here" > foundation/README.md``` 
 
### Start The Linux 
```powershell 
wsl
``` 

### Start The Ubuntu
```powerhshell 
wsl -d Ubuntu
``` 

### Change the directory :
```
cd ~
```
### Open a file into brwoser through the command line
```
explorer.exe idex.html
```
