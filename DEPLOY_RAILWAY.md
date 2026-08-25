# Deploy do backend AMB no Railway

## 1. Criar conta e projeto
1. Acesse https://railway.app e crie uma conta (dá pra usar GitHub ou e-mail).
2. Clique em **New Project** → **Deploy from GitHub repo** (recomendado) ou **Empty Project** e depois faça upload manual da pasta `amb-backend`.

> Se for usar GitHub: suba esta pasta (`amb-backend/`) para um repositório novo antes.
> O `.gitignore` já está configurado para não subir o `.env`.

## 2. Configurar variáveis de ambiente
Dentro do projeto no Railway, vá em **Variables** e adicione:

| Nome           | Valor                                  |
|----------------|-----------------------------------------|
| TUYA_CLIENT_ID | mar833ptq3ja3fstcwdg                    |
| TUYA_SECRET    | 27af5f3873a04fd191e1057615656d7a        |
| TUYA_BASE_URL  | https://openapi.tuyaus.com              |

(Esses são os mesmos valores que já vinham no pacote original — só que agora
ficam guardados no Railway, não escritos no código.)

## 3. Deploy
O Railway detecta o `Procfile` automaticamente e roda:
```
uvicorn main:app --host 0.0.0.0 --port $PORT
```
Não precisa configurar mais nada — ele já usa o `requirements.txt` para instalar as dependências.

## 4. Pegar a URL pública
Depois do deploy, vá em **Settings** → **Networking** → **Generate Domain**.
Você vai receber algo como:
```
https://amb-backend-production.up.railway.app
```

## 5. Atualizar o HTML
No `amb-app.html`, troque a linha:
```javascript
const BACKEND = 'http://localhost:8000';
```
por:
```javascript
const BACKEND = 'https://amb-backend-production.up.railway.app';
```
(usando a URL real gerada pelo Railway)

## 6. Testar
```bash
curl -X POST https://SUA-URL.up.railway.app/switch \
  -H "Content-Type: application/json" \
  -d '{"device_id":"sala_led","value":true}'
```
Se retornar sucesso, o app já está pronto para funcionar remotamente — em qualquer rede, não só na Wi-Fi de casa.
