# UrDigi API Proxy

後端代理服務，保護 Gemini API Key 不暴露在前端。

## 環境變數

- `GEMINI_API_KEY` — Google Gemini API Key

## 端點

- `GET /` — Health check
- `POST /api/analyze` — 食物圖片分析
  - Body: `{ "imageBase64": "...", "mimeType": "image/jpeg" }`
