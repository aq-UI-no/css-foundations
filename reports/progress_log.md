# Progress Log

## Jan 5, 2026
### Setup
- Used Ubuntu terminal (WSL) for development.
- Navigated to Windows project folder through `/mnt/c/...`.
- Created and activated a Python virtual environment (.venv).
- Fixed pip issue by ensuring pip was installed inside the venv (`python -m ensurepip`).
- Installed core packages (numpy, pandas, matplotlib, seaborn, jupyter).
- Created research-grade repo structure and .gitignore.

### Notes / Challenges
- Desktop path was inside OneDrive (`/mnt/c/Users/.../OneDrive/Desktop/...`).
- Encountered pip "externally managed environment" error because system pip was being used instead of venv pip.
- Resolved by using `python -m pip` and upgrading pip inside the venv.

### Next steps (Jan 6, 2026)
- Start Python basics notebook: variables, loops, functions.
- Create first scripts folder practice file.
