# Installation

## Prerequisites
- Python 3.8+
- Tk runtime (Linux): `sudo apt install python3-tk`

## Setup
```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
```

> **Optional map**: The map uses `tkintermapview`. If you don’t want map features, remove it (and `pillow`, `geocoder`, `pyperclip`) from `requirements.txt` and reinstall.

## Run
```bash
python wigleGUI.py
```

If this is your first run, set credentials via **Settings → WiGLE Credentials…**.
