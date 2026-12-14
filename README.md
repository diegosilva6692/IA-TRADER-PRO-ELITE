# IA-TRADER-PRO-ELITE
AI TRADER PRO ELITE - Plataforma de análise e sinais Binance
cat > backend/main.py <<'PY'

from fastapi import FastAPI

import requests

app = FastAPI(title="AI TRADER PRO ELITE")

@app.get("/")

def inicio():

    return {"status": "ONLINE", "sistema": "AI TRADER PRO ELITE"}

@app.get("/preco")

def preco():

    url = "https://api.binance.com/api/v3/ticker/price"

    r = requests.get(url, params={"symbol": "BTCUSDT"}, timeout=10)

    return r.json()

@app.get("/sinal")

def sinal():

    url = "https://api.binance.com/api/v3/klines"

    r = requests.get(url, params={

        "symbol": "BTCUSDT",

        "interval": "1m",

        "limit": 50

    }, timeout=10)

    candles = r.json()

    fechamentos = [float(c[4]) for c in candles]

    media_curta = sum(fechamentos[-9:]) / 9

    media_longa = sum(fechamentos[-21:]) / 21

    if media_curta > media_longa:

        sinal = "COMPRA"

    elif media_curta < media_longa:

        sinal = "VENDA"

    else:

        sinal = "AGUARDAR"

    return {

        "ativo": "BTCUSDT",

        "timeframe": "M1",

        "sinal": sinal,

        "media_curta": media_curta,

        "media_longa": media_longa,

        "modo": "SIMULADO"

    }

P
