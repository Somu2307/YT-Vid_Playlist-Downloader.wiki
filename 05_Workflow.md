# 📂 Folder Structure & How It Works

## 📁 Folder Structure

```
/project-root
├── videometadata_v0.2.py      # Metadata extraction logic
├── run_all.py                 # Main runner script
├── /downloads/                # Temp files (ignored in Git)
├── /outputs/                  # Final Excel/CSV outputs
├── requirements.txt           # Dependencies
├── .gitignore                 # Ignore unwanted files
└── README.md                  # Project summary
```

## 📋 How It Works

1. Install requirements:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the script with a playlist URL:
   ```bash
   python videometadata_v0.2.py
   ```

3. Output file will be saved in `/outputs/`

4. (Planned) Host backend on Railway, frontend on Vercel