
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