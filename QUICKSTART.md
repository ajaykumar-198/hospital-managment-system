# Quick Start Guide for Windows

## One-Click Setup (Optional)

If you want to quickly set up the environment, run this PowerShell script:

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
& "venv\Scripts\Activate.ps1"

# Install dependencies
pip install -r requirements.txt

# Run the application
python run.py
```

## Manual Setup Steps

1. **Create Virtual Environment**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Application**
   ```bash
   python run.py
   ```

4. **Access the System**
   - Open browser and go to: http://localhost:5000
   - Register a new account
   - Start using the system!

## Troubleshooting

- If you get `'python' is not recognized`, use `python3` instead
- If port 5000 is busy, edit `run.py` and change the port number
- Make sure you're in the project directory when running commands
