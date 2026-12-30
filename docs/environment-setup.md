# Project-2027 – Environment Setup

## 1. Operating Environment

- OS: Windows
- Editor: Visual Studio Code
- Shell: PowerShell 7
- GitHub Account: pkmadiraju

## 2. Git & GitHub

- Git Version: 2.52.0.windows.1
- Repository: dbre-portfolio
- Remote: https://github.com/pkmadiraju/dbre-portfolio.git
- Default Branch: main
- Local Repository Path: J:\Tech\dbre-portfolio

### Git Configuration

- Username: pkmadiraju
- Email: 258626702+pkmadiraju@users.noreply.github.com
- Default Editor: VS Code

### Restore Procedure

1. Install Git for Windows.
2. Configure Git username and email.
3. Clone the repository.
4. Open the repository in VS Code.

## 3. VS Code

### Essential Extensions

- Python – Microsoft
- Pylance – Microsoft
- Python Debugger – Microsoft
- YAML – Red Hat
- HashiCorp Terraform
- Ansible – Red Hat
- PostgreSQL – Microsoft (already installed)

### Configuration

- Settings Sync: Enabled
- Settings Sync Account: GitHub
- Default Terminal: PowerShell 7
- Shared Workspace Settings: .vscode/settings.json

## 4. Obsidian

- Vault Location: J:\Tech\dbre-portfolio\notes
- Daily Notes Folder: daily
- Templates Folder: templates

### Templates

- Learning Note Template
- Daily Progress Template

### Restore Procedure

1. Install Obsidian.
2. Select Open folder as vault.
3. Open the repository's notes folder.
4. Verify Daily Notes and Templates settings.

## 5. Python Environment

### Installed Python Versions

- Python 3.15.3
- Python 3.14.11
- Python 3.9.5

### Project-2027 Python Configuration

- Project Python version: 3.14.11
- Environment type: Python virtual environment
- Environment directory: `.venv`
- Virtual environment interpreter: `.venv\Scripts\python.exe`
- Package manager: pip
- VS Code interpreter: `.venv` (Workspace)
- Automatic terminal activation: Enabled

### Create the Virtual Environment

From the repository root:

```powershell
py -3.14 -m venv .venv
```

### Activate the Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### Verify the Environment

```powershell
python --version
python -m pip --version
python -c "import sys; print(sys.executable)"
```

### Recovery Instructions

1. Install Python 3.14.
2. Clone the `dbre-portfolio` repository.
3. Open the repository in VS Code.
4. Create the virtual environment using the command above.
5. Select `.venv` as the VS Code workspace interpreter.
6. Install project dependencies when documented.

The `.venv` directory is excluded from Git and must be recreated on a replacement machine.

## 6. Recovery Principle

GitHub is the primary source of truth for:

- Source code
- Learning notes
- Scripts
- Labs
- Terraform and Ansible configurations
- Project documentation

Never commit credentials, passwords, tokens or private keys.
