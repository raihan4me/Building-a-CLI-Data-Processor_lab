# Task 1: Setting Up the Environment

Ubuntu 24.04 blocks pip install into the system Python (PEP 668), so a virtual
environment was created and `requests` installed inside it.

## Commands
```bash
sudo apt update
sudo apt install -y python3 python3-venv
mkdir -p ~/data-processor && cd ~/data-processor
python3 -m venv .venv
source .venv/bin/activate
pip install requests==2.32.3
python3 --version
python3 -c "import requests; print(requests.__version__)"
Python 3.12.x
2.32.3
