# 🚀 Listentics – Streamlit App

Dieses Projekt ist eine Streamlit-Anwendung.

---

## Setup

### 1. Virtuelle Umgebung erstellen

```bash
python3.11 -m venv venv
```

Falls du kein Python 3.11 hast:

```bash
python3 -m venv venv
```

---

### 2. Virtuelle Umgebung aktivieren

**macOS / Linux:**

```bash
source venv/bin/activate
```
---

### 3. Dependencies installieren

```bash
pip install -r requirements.txt
```

---

## App starten

```bash
streamlit run app.py
```

---

## 📁 Projektstruktur

```text
listentics/
  venv/              # virtuelle Umgebung (nicht im Git)
  app.py             # Einstiegspunkt der App
  requirements.txt   # Python Abhängigkeiten
  .gitignore
  README.md
  src/               # Business-Logik
  pages/             # Streamlit Multi-Page Views
  assets/            # Bilder / statische Dateien
  data/              # Daten (optional)
```

---

## Virtuelle Umgebung deaktivieren

```bash
deactivate
```

---