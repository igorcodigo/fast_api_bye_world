# Fast API Simple

<!-- repos-pai:inicio -->
> **Repositório pai:** [`Projetos_Para_Aprendizado__Back_End`](https://github.com/igorcodigo/Projetos_Para_Aprendizado__Back_End) — pasta `Projetos_Para_Aprendizado/Back_End`
<!-- repos-pai:fim -->

Hello World com FastAPI rodando na porta 4051.

## Deploy na VPS

### 1. Instalar Python e dependências do sistema

```bash
sudo apt update && sudo apt install -y git python3 python3-pip
```

### 2. Instalar o UV

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
```

### 3. Clonar e instalar

```bash
git clone <url-do-repo>
cd pasta
uv sync
```

### 4. Rodar

```bash
uv run uvicorn main:app --host 0.0.0.0 --port 4051
```

Acesse `http://<IP-DA-VPS>:4051` no navegador.

> Se a porta estiver bloqueada: `sudo ufw allow 4051`

Para rodar em background (sobrevive ao fechar o terminal):

```bash
nohup uv run uvicorn main:app --host 0.0.0.0 --port 4051 > app.log 2>&1 &
```

Para parar: `kill $(lsof -t -i:4051)`

---

### Produção com systemd (opcional)

Crie `/etc/systemd/system/fastapi-hello.service`:

```ini
[Unit]
Description=FastAPI Hello World
After=network.target

[Service]
User=<USER>
WorkingDirectory=/home/<USER>/fast-api-simple
ExecStart=/home/<USER>/fast-api-simple/.venv/bin/uvicorn main:app --host 0.0.0.0 --port 4051
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable fastapi-hello
sudo systemctl start fastapi-hello
```

Comandos úteis:

```bash
sudo systemctl status fastapi-hello   # ver status
sudo journalctl -u fastapi-hello -f   # ver logs
sudo systemctl restart fastapi-hello   # reiniciar
```
# fast_api_deploy
# fast_api_bye_world
