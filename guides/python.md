# Python on macOS

Set up a virtual environment and run your first Python script. A virtual environment keeps your project's dependencies in its own `.venv` directory.

## 1. Check or install Python 3

Open **Terminal** and check whether Python 3 is available.

```bash
python3 --version
```

## 2. Create and activate a virtual environment

```bash
mkdir -p ~/python-project
cd ~/python-project
python3 -m venv .venv
source .venv/bin/activate
command -v python
```

## 3. Run your first script

```bash
python hello.py
```

## 4. Install packages

```bash
python -m pip install requests
```

```bash
python -m pip install -r requirements.txt
```

## 5. Deactivate and reactivate the environment

```bash
cd ~/python-project
source .venv/bin/activate
```

[Back to contents](../README.md)
