# python instalation
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12

```
# criar venv
```bash
python3 -m venv venv
```
# iniciar a venv no ubuntu
```bash
source venv/bin/activate  
```
# instalar requirements

```bash
pip install -r requirements.txt
```
## se rolar bo 

* ```bash
  pip install pydantic[email] 
  ```
---
## rodar o backend
```bash
uvicorn backend.main:app  --port 8000 --reload
```